# Arquitetura

> Entregável da linha **B3**. Diagrama da topologia e registro das decisões de design, cada uma justificada pelo paper ou pela restrição de ambiente que a forçou.
>
> Documentos relacionados: [`CONTRATOS.md`](CONTRATOS.md) (schema e API), [`CENARIOS.md`](CENARIOS.md) (o que cada cenário mede), [`RISCOS.md`](RISCOS.md), [`RUNBOOK.md`](RUNBOOK.md).

## Escopo

O laboratório tem duas camadas, e só uma delas é nossa.

A **camada do serviço** é a arquitetura interna do DynamoDB descrita no paper: partições, réplicas, Multi-Paxos, write-ahead log, scrub, admission control. Não a construímos nem a observamos diretamente — ela aparece nos experimentos apenas pelos efeitos que produz na borda.

A **camada do laboratório** é o que provisionamos e escrevemos: duas tabelas, os scripts de preparo, os quatro cenários, o servidor e o painel. É aqui que o projeto mede.

A separação importa porque define o que o trabalho pode afirmar. Nenhum cenário prova como o DynamoDB funciona por dentro; cada um verifica se o comportamento observável na borda é compatível com o que o paper descreve.

## A camada do serviço

```mermaid
flowchart TB
    C["Cliente - boto3<br/>PutItem / UpdateItem / TransactWriteItems"]
    RR["Request router"]

    subgraph REG["Regiao us-east-2 - uma particao da tabela"]
      direction LR
      LID["STORAGE REPLICA LIDER<br/>AZ a<br/>B-tree + WAL"]
      S2["Storage replica<br/>AZ b<br/>B-tree + WAL"]
      LOG["LOG REPLICA<br/>AZ c<br/>so WAL"]
    end

    S3[("S3<br/>WAL arquivado<br/>base do PITR")]

    C --> RR
    RR --> LID
    LID -- "Multi-Paxos" --> S2
    LID -- "Multi-Paxos" --> LOG
    LID -- "arquiva" --> S3
```

Cada partição é um grupo de replicação espalhado por três zonas de disponibilidade da mesma Região. Um dos membros detém a **leadership lease** e recebe todas as escritas. Uma escrita é confirmada ao cliente quando está durável em **quórum de dois dos três** — o líder e mais um membro.

A **log replica** é a economia que torna isso barato: ela mantém apenas o write-ahead log, sem a B-tree. Participa do quórum e sustenta a durabilidade, mas não serve leitura. Quando uma storage replica cai, o grupo continua aceitando escritas sem precisar copiar a B-tree inteira para um substituto.

O WAL é arquivado continuamente no S3, e é dele que saem os backups e o point-in-time restore — sem tocar na capacidade da tabela, o que é o ponto do Cenário D.

**O que este desenho não tem: replicação entre Regiões.** A conta disponível não suporta recursos entre regiões, então não há Global Table (ver [ADR-1](#adr-1--região-única)). A disponibilidade sob falha de Região inteira, da §6.1, fica sem medição.

## A camada do laboratório

```mermaid
flowchart LR
    TF["terraform/"]
    SCR["scripts/<br/>01_setup / 02_seed / 03_reset"]
    LAB["lab/<br/>aws / config / execucao"]
    CEN["scenarios/<br/>cenario_a ... cenario_d"]
    RES["results/*.json"]
    SRV["scripts/server.py<br/>Flask"]
    DASH["dashboard/dashboard.html"]
    AWS[("DynamoDB<br/>us-east-2")]

    TF -- "provisiona" --> AWS
    SCR -- "prepara e verifica" --> AWS
    LAB --- CEN
    CEN -- "exercita" --> AWS
    CEN -- "grava envelope" --> RES
    SRV -- "dispara" --> CEN
    SRV -- "le" --> RES
    SRV -- "consulta estado" --> AWS
    DASH -- "HTTP, mesma origem" --> SRV
```

O fluxo tem uma propriedade deliberada: **os cenários não dependem do servidor**. Cada um roda como script de linha de comando e grava seu envelope em `results/`. O servidor é um invólucro que dispara o mesmo código e lê os mesmos arquivos. Isso torna o painel dispensável para produzir evidência, e é o que sustenta o modo replay ([ADR-8](#adr-8--painel-servido-pelo-próprio-flask)).

### As duas tabelas

| | `Estoque` | `EstoqueThrottle` |
|---|---|---|
| Modo de cobrança | `PAY_PER_REQUEST` | `PROVISIONED`, 1 RCU / 1 WCU |
| PITR | ligado | desligado |
| Streams | `NEW_AND_OLD_IMAGES` | — |
| Chave | `produto_id` (hash) | `produto_id` (hash) |
| Conteúdo | 50 produtos × 100 unidades = 5.000 | só `prod-007` |
| Usada por | Cenários A, C e D | Cenário B |

### Onde cada cenário toca a arquitetura

| Cenário | Mecanismo exercitado | Seção do paper | Camada observada |
|---|---|---|---|
| **A** — atomicidade | `TransactWriteItems` vs. duas escritas soltas | §3 | API transacional sobre o grupo de replicação |
| **B** — throttling | admission control, burst, ausência de split em item único | §4.1.1, §4.4 | controle de admissão na partição |
| **C** — concorrência | `ConditionExpression` sobre `versao` | §3 | escrita condicional no líder |
| **D** — recuperação | `RestoreTableToPointInTime` | §5.5 | WAL arquivado no S3 |

O Cenário D é o único que atravessa para fora da partição: ele lê o log arquivado, não a tabela.

---

## Decisões de design

### ADR-1 — Região única

**Contexto.** O desenho original previa uma Global Table em três Regiões, com os Cenários A e C medindo failover e resolução de conflito entre réplicas.

**Decisão.** Abandonar a replicação entre Regiões e concentrar tudo em `us-east-2`.

**Por quê.** A conta disponível, criada na experiência de cadastro nova da AWS, não suporta recursos entre Regiões em nenhum dos planos. Não é limite de crédito: é restrição da conta. Não havia conta alternativa, e a institucional não funcionou.

**Consequência.** A §6.1 passa a ser tratada só na fundamentação teórica. Em troca, os Cenários A e C foram redesenhados para falhas que ocorrem **dentro** de uma Região — atomicidade e atualização perdida — que são mais comuns em aplicação real e produzem resultado determinístico. A perda de cobertura está registrada em [`RISCOS.md`](RISCOS.md) como I4.

### ADR-2 — Duas tabelas, uma dedicada ao throttling

**Contexto.** O Cenário B precisa de uma tabela estrangulada a 1 WCU.

**Decisão.** Criar a `EstoqueThrottle` separada, em vez de reduzir a capacidade da tabela principal.

**Por quê.** Estrangular a `Estoque` inviabilizaria os Cenários A, C e D enquanto durasse. Além disso, mudar capacidade de tabela leva tempo e o número de reduções por dia é limitado — o experimento ficaria lento e frágil.

**Consequência.** O throttling é provocado sem efeito colateral e sem espera. O custo é uma tabela a mais, de um item.

### ADR-3 — `Estoque` sob demanda, `EstoqueThrottle` provisionada

**Contexto.** As duas tabelas têm exigências opostas.

**Decisão.** `PAY_PER_REQUEST` na principal, `PROVISIONED` com 1 WCU na de throttling.

**Por quê.** A tabela principal não pode recusar escrita: se ela estrangulasse, os resultados dos Cenários A, C e D ficariam contaminados por uma falha que não é a estudada. Já o Cenário B **exige** modo provisionado — sob demanda não há limite a ultrapassar, e sem limite não há `ProvisionedThroughputExceededException` para observar.

**Consequência.** O risco R2 da matriz, de criar a tabela errada em on-demand, está coberto por verificação no `01_setup_table.py`, que falha se a `EstoqueThrottle` não estiver provisionada.

### ADR-4 — State do Terraform local

**Contexto.** O padrão para trabalho em equipe é state remoto em S3 com lock.

**Decisão.** Manter o state no disco de quem aplica. O `backend.tf.example` fica versionado para quem quiser migrar.

**Por quê.** O state remoto exigiria provisionar e configurar um bucket antes de qualquer coisa, e o projeto tem uma única pessoa aplicando infraestrutura.

**Consequência.** Outro integrante não consegue dar `terraform destroy` na infraestrutura criada por quem tem o state. O teardown é responsabilidade de quem aplicou, e está no runbook.

### ADR-5 — Contadores do script como fonte primária, não o CloudWatch

**Contexto.** O throttling e o consumo de capacidade aparecem nas métricas do CloudWatch.

**Decisão.** A evidência de cada cenário são os contadores que o próprio script mantém. O CloudWatch entra, se entrar, como conferência secundária.

**Por quê.** As métricas do CloudWatch são publicadas com atraso de cerca de cinco minutos. Numa demonstração ao vivo, o painel mostraria métrica vazia logo após o cenário terminar e pareceria quebrado — é o risco R7.

**Consequência.** O cruzamento com o CloudWatch (linha D4) fica como item opcional, e sua ausência está declarada em [`cenarios/B.md`](cenarios/B.md).

### ADR-6 — Envelope JSON versionado como evidência

**Contexto.** Os resultados precisam sobreviver à infraestrutura, que será destruída antes da entrega.

**Decisão.** Cada execução grava um envelope com `schema_version`, parâmetros, métricas, duração e erro em `results/`, versionado no Git. O formato está congelado em [`CONTRATOS.md`](CONTRATOS.md).

**Por quê.** O contrato congelado permitiu que cenários, servidor e painel evoluíssem em paralelo sem coordenação. E o arquivo é o que resta depois do `terraform destroy`: a evidência do trabalho não depende de nenhuma conta AWS continuar existindo.

**Consequência.** O `lab/execucao.py` grava o envelope **sempre**, inclusive quando o cenário levanta exceção — a falha vira evidência em vez de desaparecer no terminal. Ausência de arquivo significa processo encerrado, nunca cenário malsucedido.

### ADR-7 — Escrita absoluta no Cenário C

**Contexto.** O DynamoDB oferece `SET quantidade = quantidade - :n`, que é atômico no servidor.

**Decisão.** O Cenário C lê o valor, espera, e grava o resultado calculado pela aplicação.

**Por quê.** O decremento atômico **não produziria** atualização perdida. O fenômeno estudado é um padrão de uso — ler, calcular, gravar — e não um defeito do banco. Usar o operador atômico seria medir outra coisa.

**Consequência.** A escrita absoluta precisa ser apresentada como escolha deliberada, ou o cenário parece erro de implementação. Está dito em [`cenarios/C.md`](cenarios/C.md).

### ADR-8 — Painel servido pelo próprio Flask

**Contexto.** O painel é um arquivo HTML estático que consome a API.

**Decisão.** O servidor serve o HTML na raiz, em vez de o usuário abrir o arquivo direto.

**Por quê.** Página e API na mesma origem eliminam a configuração de CORS, que não acrescenta nada ao objeto do trabalho.

**Consequência.** O painel só abre com o servidor de pé. Em compensação, o modo replay funciona sem AWS nenhuma: o `/status` degrada para `AUSENTE` por tabela, com `try/except` individual, e as execuções salvas continuam sendo reapresentadas. É o plano B da apresentação.

### ADR-9 — Streams ligado, não consumido

**Contexto.** A `Estoque` tem streams habilitado com `NEW_AND_OLD_IMAGES`.

**Decisão.** Deixar ligado sem construir consumidor.

**Por quê.** É a base da extensão opcional de reconstrução de estado a partir do log, e habilitar depois exigiria mexer na infraestrutura no meio do projeto. Sem replicação entre Regiões, o stream carrega apenas as escritas da aplicação — o que, aliás, encerrou o risco R13 da matriz.

**Consequência.** Custo desprezível e a porta aberta, caso sobre tempo antes de 13/12.

---

## O que esta arquitetura não permite observar

**Falha de Região inteira** (§6.1) — não há segunda Região. É a lacuna que o ADR-1 criou.

**Adaptive capacity e GAC** (§4.1.2, §4.2) — atuam antes de o cliente ver qualquer coisa, e o sucesso deles é a *ausência* de sintoma. Nada na borda os distingue de "a carga simplesmente coube".

**Multi-Paxos, eleição de líder e scrub** (§3, §5.3) — são internos à partição e não têm manifestação observável pela API em operação normal. O projeto os descreve na fundamentação; não os mede.

**Split de partição** (§4.4) — o Cenário B produz o caso em que o paper diz que o split **não** acontece (carga em item único). O caso positivo, em que ele acontece, exigiria volume fora do escopo.

Essa lista é parte do resultado, não uma deficiência a esconder: ela delimita o que as medições do projeto autorizam a afirmar.
