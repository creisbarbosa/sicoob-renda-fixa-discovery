# Documentos para construção da solução de back-end

> **Antes de ler:** Este guia diz quais documentos o time de desenvolvimento precisa para construir a solução e em que ordem lê-los. É um mapa de leitura, não uma especificação. Termos no [glossário](../entrega/glossario.md).

## Objetivo

Este guia organiza os documentos e diagramas mais importantes para transformar uma decisão de produto em uma solução de back-end construível, testável e operável.

Ele foi pensado para a solução priorizada do case: **posição confiável e acompanhável de renda fixa** — uma capacidade com escopo mínimo (estado acompanhável, posição completa com data-base e erro semântico) e incrementos condicionados. Data freshness — há quanto tempo o dado foi atualizado — é medido pela idade/defasagem do dado (data age/lag).

A ideia não é produzir documento por burocracia. Cada documento existe para responder a uma pergunta que, se ficar ambígua, vira retrabalho, erro de implementação, divergência financeira ou risco operacional.

---

## 1. Mapa geral

```mermaid
flowchart TB
    A["1. Decisão de produto<br/>problema, escopo e trade-off"] --> B["2. Arquitetura da solução<br/>contexto, containers e responsabilidades"]
    B --> C["3. Modelo de domínio e dados<br/>entidades, relações e fonte da verdade"]
    C --> D["4. Máquinas de estados<br/>transições, exceções e idempotência"]
    D --> E["5. Contratos de API e eventos<br/>schemas, erros e versionamento"]
    E --> F["6. Fluxos e sequências<br/>caminho feliz e exceções"]
    F --> G["7. Regras e cálculos<br/>elegibilidade, impostos e líquido"]
    G --> H["8. Qualidade e validação<br/>testes, conciliação e métricas"]
    H --> I["9. Implantação e operação<br/>rollout, observabilidade e runbooks"]
```

---

## 2. Documentos essenciais

### 2.1 Documento de decisão de produto

**Pergunta que responde:** por que esta solução, para quem, com qual escopo e com quais trade-offs?

**Conteúdo mínimo:**

- problema raiz e evidências;
- atores afetados;
- metas e guardrails;
- alternativas consideradas;
- critérios de decisão;
- solução priorizada;
- escopo e não escopo;
- riscos e incertezas;
- métricas de sucesso e de alerta.

**Visual recomendado:** mapa causal, Opportunity Solution Tree e service blueprint.

**No case:** já está representado principalmente por `briefing-case`, `analise-classificacao-feedbacks` e `restricoes-solucao-priorizada`.

### 2.2 Arquitetura da solução

**Pergunta que responde:** quais sistemas participam, onde cada responsabilidade vive e como os dados fluem?

**Conteúdo mínimo:**

- contexto do sistema;
- canais consumidores;
- APIs e serviços;
- core, liquidação e cargas;
- modelo canônico de investimento;
- cache, filas ou eventos, se existirem;
- suporte e operação;
- dependências externas;
- decisões arquiteturais relevantes e alternativas descartadas.

**Visual recomendado:** diagrama de arquitetura conceitual; em um projeto real, evoluir para C4 Context e Container.

**No case:** o diagrama conceitual está em `restricoes-solucao-priorizada`, sem prescrever tecnologia que o case não fornece.

### 2.3 Modelo de domínio e dados

**Pergunta que responde:** quais são as entidades, como se relacionam, quem é dono de cada dado e qual é a fonte da verdade?

**Entidades prováveis:**

- cooperado;
- cooperativa;
- conta;
- produto/emissão;
- operação/lote de investimento;
- posição;
- movimentação;
- solicitação de aplicação/resgate/cancelamento;
- estado da operação;
- evento de liquidação;
- regra de elegibilidade;
- cálculo de impostos e líquido.

**Conteúdo mínimo:**

- diagrama entidade-relacionamento;
- dicionário de dados;
- chaves e identificadores;
- cardinalidades;
- invariantes financeiras;
- origem e destino de cada campo;
- data-base e data freshness (idade/defasagem do dado);
- regras de conciliação;
- retenção e auditoria.

**Visual recomendado:** ERD em Mermaid.

**Exemplo conceitual:**

```mermaid
erDiagram
    COOPERADO ||--o{ CONTA : possui
    COOPERATIVA ||--o{ CONTA : mantem
    CONTA ||--o{ OPERACAO_INVESTIMENTO : possui
    PRODUTO ||--o{ OPERACAO_INVESTIMENTO : origina
    OPERACAO_INVESTIMENTO ||--|| POSICAO : possui
    OPERACAO_INVESTIMENTO ||--o{ MOVIMENTACAO : gera
    OPERACAO_INVESTIMENTO ||--o{ EVENTO_ESTADO : registra
    OPERACAO_INVESTIMENTO ||--o{ SOLICITACAO : recebe
    SOLICITACAO ||--o{ EVENTO_ESTADO : produz
```

Este ERD é conceitual. Ele não substitui o desenho físico do banco nem afirma que todas essas tabelas devam ser criadas.

### 2.4 Máquinas de estados

**Pergunta que responde:** em quais estados uma operação pode estar, quais transições são permitidas e o que acontece em erro, rejeição, cancelamento e nova tentativa?

**Conteúdo mínimo:**

- estados;
- eventos que disparam transições;
- condições/guards;
- estados terminais;
- transições proibidas;
- idempotência;
- concorrência;
- timeout e retry;
- compensação ou reversão;
- mensagem e próximo passo para o cooperado em cada estado.

**Visual recomendado:** `stateDiagram-v2` em Mermaid.

**No case:** máquinas de estados de aplicação, resgate e posição estão em `restricoes-solucao-priorizada` e detalhadas em `epicos-historias.md`, complementadas pelo fluxo ponta a ponta em `fluxograma-solucao.md`.

### 2.5 Contratos de API e eventos

**Pergunta que responde:** exatamente o que cada consumidor envia, recebe e pode esperar em sucesso, erro, atraso e indisponibilidade?

**Conteúdo mínimo:**

- endpoints e finalidade;
- autenticação e autorização, com identidade do cooperado validada contra o contexto autenticado (divergência: 403, sem vazar dado) e cancelamento com escopo de escrita;
- envelope único `{mensagens, resultado}` em sucesso e erro;
- parâmetros e schemas, incluindo `POST /api/v2/titulos/disponiveis` com corpo `{idCliente, numCooperativa, numConta}`;
- exemplos de request/response;
- códigos de erro semânticos;
- paginação e filtros;
- idempotency key;
- correlation ID;
- versionamento e compatibilidade;
- limites de taxa;
- timeout e retry;
- eventos publicados/consumidos, se houver;
- data-base e data freshness em respostas de posição.

**Visual recomendado:** tabela de endpoints complementada por exemplos JSON e diagrama de sequência. Em projeto real, OpenAPI para REST e AsyncAPI para eventos.

**No case:** o contrato está traduzido em `api/documentacao-tecnica-api.md`, na especificação OpenAPI e na collection de exemplos, preservando os recursos (exceto o cancelamento) em `/api/v2`.

### 2.6 Fluxos e diagramas de sequência

**Pergunta que responde:** em que ordem cooperado, canal, API, core, liquidação e posição interagem?

**Fluxos mínimos:**

- aplicação aceita e liquidada;
- aplicação rejeitada por regra;
- aplicação com falha temporária e nova tentativa;
- aplicação em fim de semana ou fora da janela;
- consulta de posição atualizada;
- consulta de posição atrasada;
- resgate elegível;
- resgate em carência;
- cancelamento dentro e fora da janela;
- divergência entre estado, posição e movimentação.

**Visual recomendado:** `sequenceDiagram` para interações entre sistemas e fluxograma para decisão do cooperado. Os nove diagramas de sequência deste case estão na [seção 3](#3-diagramas-de-sequência-do-case).

**No case:** os fluxos de sequência (consulta, aplicação, resgate, cancelamento, falha com nova tentativa, Plano B, liquidação com conciliação, suporte e comparação de títulos) estão na [seção 3](#3-diagramas-de-sequência-do-case), com os endpoints, os estados e os códigos do contrato. A visão resumida da linha do tempo e a premissa de cancelamento 17h × 17:59 estão em `fluxograma-solucao.md`, `restricoes-solucao-priorizada.md` e `epicos-historias.md`.

### 2.7 Matriz de regras de negócio e cálculos

**Pergunta que responde:** quando uma operação é permitida, quanto vale líquido e quais premissas sustentam o número exibido?

**Conteúdo mínimo:**

- regras por produto: RDC, LCI e LCA;
- valor mínimo e máximo;
- carência, vencimento e liquidez;
- janela de aplicação, resgate e cancelamento;
- resgate parcial;
- IR, IOF, custos e líquido;
- rentabilidade percentual;
- comparação com CDI;
- arredondamento;
- data-base;
- exemplos numéricos de conferência.

**Visual recomendado:** tabela de decisão para regras e exemplos calculados passo a passo. Tabela aqui é adequada porque a informação é combinatória e precisa ser auditável.

**No case:** este documento é importante para não expor líquido ou rentabilidade com semântica errada.

### 2.8 Integrações, dependências e reconciliação

**Pergunta que responde:** o que acontece quando core, carga, cache ou canal falham, atrasam ou divergem?

**Conteúdo mínimo:**

- mapa de dependências;
- dono de cada integração;
- SLA/SLO esperado;
- timeout, retry e circuit breaker;
- fila, reprocessamento e dead-letter, se aplicável;
- conciliação entre solicitação, liquidação, posição, movimentação e conta;
- tratamento de duplicidade;
- backfill e correção de dados;
- plano de contingência.

**Visual recomendado:** mapa de dependências e fluxo de reconciliação.

**No case:** é especialmente importante porque estado provisório não pode duplicar saldo nem divergir da posição final.

### 2.9 Segurança, privacidade e auditoria

**Pergunta que responde:** quem pode ver ou movimentar o quê, e como provamos o que aconteceu?

**Conteúdo mínimo:**

- autenticação e autorização por cooperado, conta e cooperativa, com identidade validada contra o contexto autenticado (403 em divergência) e cancelamento exigindo escopo de escrita;
- prevenção de acesso a operação de outro cooperado;
- dados sensíveis e minimização;
- trilha de auditoria;
- registro de consentimento/autorização quando aplicável;
- proteção contra abuso e enumeração;
- retenção de logs e evidências;
- requisitos de compliance e conduta.

**Visual recomendado:** matriz de permissões e, em projeto real, threat model.

### 2.10 Qualidade, testes e validação

**Pergunta que responde:** como saberemos que a solução funciona financeira, técnica e experencialmente?

**Conteúdo mínimo:**

- testes unitários de regra e cálculo;
- testes de contrato de API;
- testes de integração;
- testes de máquina de estados;
- testes de idempotência e concorrência;
- testes de carga em pico;
- testes de conciliação;
- testes de compreensão com cooperados;
- critérios de aceite;
- métricas de produto, guardrails e alertas.

**Visual recomendado:** pirâmide ou matriz de testes ligada a riscos, não apenas lista genérica de tipos de teste.

### 2.11 Implantação, observabilidade e operação

**Pergunta que responde:** como a solução entra em produção sem quebrar confiança e como a operação reage quando algo sai do esperado?

**Conteúdo mínimo:**

- rollout gradual e feature flags;
- migração e backfill;
- rollback;
- logs, métricas e traces;
- dashboards de latência, erro, data freshness e divergência;
- alertas;
- runbooks de incidente;
- roteiros de suporte;
- comunicação para cooperativas;
- responsáveis e escalonamento.

**Visual recomendado:** linha do tempo de rollout e mapa de observabilidade.

---

## 3. Diagramas de sequência do case

Estes nove diagramas mostram, passo a passo, como canal, API v2, modelo canônico, core e liquidação, dados e suporte interagem. Os nomes de endpoints, cabeçalhos, estados (`estado`), códigos HTTP e códigos de erro são os de `api/documentacao-tecnica-api.md` e do OpenAPI; as regras vêm de `solucao/restricoes-solucao-priorizada.md` (seções 16 a 19) e de `handoff/tradeoff-backlog.md` (seção 11.5). Em cada diagrama, as bolinhas numeradas são os passos citados na lista "O que o back-end precisa garantir". As histórias em `handoff/epicos-historias.md` apontam para estas seções, para a sequência não ser repetida.

**Como ler:** seta sólida é chamada; seta tracejada é retorno; o quadro amarelo é uma regra ou premissa; `alt`, `opt`, `par` e `loop` são, nessa ordem, caminhos alternativos, trechos opcionais, ações ao mesmo tempo e repetição.

| Diagrama | Cobre | Histórias |
|---|---|---|
| [3.1 Consultar posição e histórico](#31-consultar-posição-e-histórico) | Posição, histórico, data-base e cache | US1, US3, US7 |
| [3.2 Aplicar, caminho feliz](#32-aplicar-caminho-feliz) | Prévia, solicitação idempotente e aceite | US2, US4 |
| [3.3 Resgatar, com elegibilidade e carência](#33-resgatar-com-elegibilidade-e-carência) | Prévia do resgate, carência e aceite | US4, US5 |
| [3.4 Cancelar e a corrida com a liquidação](#34-cancelar-e-a-corrida-com-a-liquidação) | Transição atômica e cancelamento recusado | US2, US5 |
| [3.5 Falha e nova tentativa segura](#35-falha-e-nova-tentativa-segura) | Erro com motivo, retry e idempotência | US5 |
| [3.6 Plano B: o core não envia eventos](#36-plano-b-o-core-não-envia-eventos) | Registro na borda e conciliação | US2, US7 |
| [3.7 Liquidação e conciliação](#37-liquidação-e-conciliação) | Liquidação, carga, conciliação e data freshness | US2, US7 |
| [3.8 Suporte e cooperativa leem a mesma linha do tempo](#38-suporte-e-cooperativa-leem-a-mesma-linha-do-tempo) | Linha do tempo e histórico para o atendimento | US2, US3, US7 |
| [3.9 Comparar títulos](#39-comparar-títulos) | Catálogo em cache, campos comparáveis e elegibilidade | US6 |

### 3.1 Consultar posição e histórico

O cooperado abre os investimentos. A API serve a posição de cache ou do modelo canônico e devolve sempre a data-base e a idade do dado. Se o canal já tem o `ETag` da posição, a API responde `304`, sem corpo, quando nada mudou. O histórico usa o mesmo caminho, com paginação por cursor.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant API as API v2
    participant Cache as Cache com data-base
    participant Modelo as Modelo canônico
    participant Dados as Dados (POSICAO e MOVIMENTO)
    Cooperado->>Canal: Abre os investimentos
    Canal->>API: GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao<br/>Authorization, X-Correlation-Id e If-None-Match (se houver ETag)
    API->>Cache: Busca a posição e o ETag atual (TTL e invalidação por evento, P02)
    alt Cache válido
        Cache-->>API: Posição com dataBase, idadeDadoSegundos e ETag
    else Cache vazio ou invalidado
        API->>Modelo: Lê a posição por lote e as solicitações pendentes
        Modelo->>Dados: Lê POSICAO (carga D1, D0 só se T03 provar)
        Dados-->>Modelo: Posição com a data-base da carga
        Modelo-->>API: Posição conciliada e solicitacoesPendentes
        API->>Cache: Grava a posição com dataBase e ETag
    end
    alt If-None-Match coincide com o ETag atual
        API-->>Canal: 304 Not Modified, sem corpo
        Canal-->>Cooperado: Mostra a posição guardada, com a mesma data-base
    else Sem ETag ou ETag diferente
        API-->>Canal: 200 OPERACAO_CONCLUIDA com ETag, resumo, operacoes, solicitacoesPendentes,<br/>dataBase, idadeDadoSegundos, situacaoDataFreshness e estadoPosicao
        alt ATUALIZADO
            Canal-->>Cooperado: Posição com data-base
        else DEFASADO ou DESCONHECIDO
            Canal-->>Cooperado: Posição com data-base e idade do dado, nunca como se fosse atual
        end
    end
    Cooperado->>Canal: Abre o histórico
    Canal->>API: GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes<br/>filtros (produto, tipo, idOperacao, estado, período), limite e cursor
    API->>Modelo: Lê o histórico consolidado (a partir de MOVIMENTO)
    Modelo-->>API: Movimentações com idMovimentacao estável
    API-->>Canal: 200 com movimentações, filtrosAplicados, proximoCursor,<br/>dataBase, idadeDadoSegundos, situacaoDataFreshness e ETag
    opt Detalhe de uma operação
        Canal->>API: GET /api/v2/operacoes/{idOperacao}/detalhes<br/>If-None-Match (se houver ETag)
        API->>Modelo: Lê o lote com líquido estimado, elegibilidade e data-base
        Modelo-->>API: Operação com as datas completas
        API-->>Canal: 200 com líquido estimado, elegibilidade, dataBase, idadeDadoSegundos e ETag
    end
    opt Origem indisponível e sem dado servível
        API-->>Canal: 503 SERVICO_INDISPONIVEL
        Note over API,Canal: nunca zero nem lista vazia como se fosse verdade
    end
```

**O que o back-end precisa garantir**

- Passos 3 e 4: o cache é subordinado à data freshness. A invalidação é por evento (após aplicar, resgatar, cancelar e carga), e o estado de uma solicitação nunca fica preso em cache defasado.
- Passos 5 a 9: a posição lida do modelo traz a data-base da carga; os pendentes vêm separados e não entram no resumo (não duplicam saldo).
- Passos 10 e 11: o `ETag` é derivado da `dataBase` e do conteúdo (o algoritmo não é especificado). Se o `If-None-Match` coincide com o atual, a resposta é `304 Not Modified`, sem corpo, e o canal reaproveita a posição guardada com a mesma data-base. O mesmo vale para o histórico e o detalhe.
- Passo 12: toda resposta de leitura traz `dataBase`, `idadeDadoSegundos` e `situacaoDataFreshness` (`ATUALIZADO`, `DEFASADO` ou `DESCONHECIDO`). A posição traz também `estadoPosicao` (`SEM_POSICAO_FINAL`, `EM_CONCILIACAO`, `ATUALIZADA`, `DESATUALIZADA`, `DIVERGENTE`, `INDISPONIVEL` e os estados de pendência), um eixo distinto da data freshness, que mede só a idade do dado.
- Passo 14: `DEFASADO` e `DESCONHECIDO` são rotulados no canal; o número defasado não aparece como atual.
- Passos 16 a 19: o histórico usa cursor, limite máximo de 100 e ordenação estável, e não devolve o histórico inteiro. Os filtros são `produto`, `tipo`, `idOperacao`, `estado`, `dataInicio` e `dataFim` (período máximo de 24 meses, `P05`); a resposta ecoa `filtrosAplicados` e traz `dataBase`, `idadeDadoSegundos` e `situacaoDataFreshness`.
- Passos 20 a 23 (opcional): o detalhe de uma operação traz as datas completas, o líquido estimado, a elegibilidade e a data-base, sem dado financeiro novo.
- Passo 24: sem dado servível, a resposta é `503 SERVICO_INDISPONIVEL`, e o canal mostra a indisponibilidade.

### 3.2 Aplicar, caminho feliz

O cooperado confere as regras antes de confirmar e depois confirma. A solicitação é registrada uma única vez (idempotência), passa por `SOLICITADA` e `EM_VALIDACAO` e termina o trecho em `ACEITA_PENDENTE_LIQUIDACAO`, visível como pendente.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant API as API v2
    participant Modelo as Modelo canônico
    participant Core as Core e liquidação
    Cooperado->>Canal: Escolhe o título e informa o valor
    Canal->>API: POST /api/v2/titulos/aplicar/pre-validacao<br/>idCliente, numCooperativa, numConta, idTitulo e valor
    API->>Core: Confere saldo, mínimo, janela e regra do título
    Core-->>API: Regras e saldo
    API-->>Canal: 200 OPERACAO_CONCLUIDA com elegivel, previsaoLiquidacao, prazoCancelamento,<br/>dataFimCarencia, dataVencimento, regraTributariaId e versaoRegra<br/>(abaixo do mínimo: elegivel false, ABAIXO_DO_MINIMO, valorMinimo e valorFaltante)
    Canal-->>Cooperado: Mostra as regras, a carência e a previsão antes de confirmar
    Cooperado->>Canal: Confirma a aplicação
    Note over Canal,API: Idempotency-Key estável por intenção
    Canal->>API: POST /api/v2/titulos/aplicar<br/>Idempotency-Key e X-Correlation-Id
    API->>Modelo: Registra a solicitação com o estado SOLICITADA e a chave
    API->>Core: Valida elegibilidade, saldo e janela (EM_VALIDACAO)
    Core-->>API: Aceite
    API->>Modelo: Grava o estado ACEITA_PENDENTE_LIQUIDACAO e a previsão
    API-->>Canal: 202 SOLICITACAO_ACEITA com idSolicitacao, estado,<br/>podeCancelar e prazoCancelamento
    Canal-->>Cooperado: Aplicação aceita e pendente de liquidação
    Note over Canal,Cooperado: 202 não é conclusão:<br/>a posição final só vem depois da liquidação
    Canal->>API: GET /api/v2/solicitacoes/{idSolicitacao}
    API-->>Canal: 200 com o estado atual, podeCancelar e prazoCancelamento
```

**O que o back-end precisa garantir**

- Passos 2 a 5: a pré-validação não persiste movimentação; a prévia é só leitura e mostra o que vai valer (prazo de cancelamento, carência e vencimento), a `regraTributariaId` e a `versaoRegra` usada, a mesma do catálogo. Valor abaixo do mínimo na prévia continua `200` com `elegivel: false` e `ABAIXO_DO_MINIMO` em `mensagens[]`, com `valorMinimo` e `valorFaltante` em `resultado`; o `422` fica para a tentativa de aplicar.
- Passo 8: a `Idempotency-Key` é gerada uma vez por intenção do cooperado e reutilizada em retry; nova intenção, nova chave.
- Passo 9: a mesma chave com o mesmo payload devolve a mesma solicitação, sem duplicar a movimentação.
- Passos 9, 10 e 12: a solicitação registra os estados na ordem `SOLICITADA`, `EM_VALIDACAO` e `ACEITA_PENDENTE_LIQUIDACAO`, e a confirmação revalida saldo, janela e elegibilidade.
- Passo 13: a resposta é `202 SOLICITACAO_ACEITA` com `estado` explícito; `idOperacao` ainda é `null` (só existe depois da liquidação), e o valor pendente não entra na posição final. O cancelamento e a linha do tempo usam o `idSolicitacao` deste `202` (seções 3.4 e 3.8).
- Passos 15 e 16: a consulta da solicitação devolve o estado atual, `podeCancelar` e `prazoCancelamento`, para o canal nunca inferir.

### 3.3 Resgatar, com elegibilidade e carência

A elegibilidade é um campo da prévia, não um estado. Em carência, a prévia responde `200` com `elegivel: false` e o motivo; a tentativa direta de resgatar devolve `409` e não cria solicitação.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant API as API v2
    participant Modelo as Modelo canônico
    participant Core as Core e liquidação
    Cooperado->>Canal: Escolhe a operação e o valor do resgate
    Canal->>API: POST /api/v2/titulos/resgatar/pre-validacao<br/>idCliente, numCooperativa, numConta, idOperacao e valor
    API->>Modelo: Lê o lote, a carência e a elegibilidade
    Modelo-->>API: Operação ATIVA com data-base
    alt Elegível
        API-->>Canal: 200 elegivel true com bruto, IR, IOF, custos, líquido estimado,<br/>data-base do cálculo, previsaoLiquidacao, prazoCancelamento, regraTributariaId e versaoRegra
        Canal-->>Cooperado: Mostra o líquido estimado e a previsão
        Cooperado->>Canal: Confirma o resgate
        Canal->>API: POST /api/v2/titulos/resgatar<br/>Idempotency-Key e X-Correlation-Id
        API->>Core: Revalida elegibilidade, saldo e janela
        Core-->>API: Aceite
        API-->>Canal: 202 SOLICITACAO_ACEITA com estado ACEITA_PENDENTE_LIQUIDACAO
    else Em carência
        API-->>Canal: 200 elegivel false com PRODUTO_EM_CARENCIA em mensagens<br/>e dataLiberacao
        Canal-->>Cooperado: Mostra o motivo e quando o resgate será possível
        opt Tentativa direta de resgate
            Canal->>API: POST /api/v2/titulos/resgatar<br/>Idempotency-Key
            API-->>Canal: 409 PRODUTO_EM_CARENCIA com proximoPasso AGUARDAR_DATA_LIBERACAO,<br/>podeTentarNovamente false e dataLiberacao
            Note over API,Canal: Nenhuma solicitação é criada
        end
    else Regra de saldo não atendida
        API-->>Canal: 422 SALDO_INSUFICIENTE ou RESIDUAL_ABAIXO_DO_MINIMO
    end
```

**O que o back-end precisa garantir**

- Passo 2: a prévia recalcula líquido e impostos sobre `POSICAO` para o valor e a data pedidos; o bruto solicitado é o `valor`.
- Passos 5 e 12: a prévia devolve `200` nos dois casos; `elegivel: false` (passo 12) é resultado esperado, e não erro de HTTP, os campos de cálculo vêm nulos e o motivo é o mesmo código `PRODUTO_EM_CARENCIA` do `409` (com `dataLiberacao`). A `regraTributariaId` e a `versaoRegra` vêm na prévia elegível.
- Passo 9: a confirmação sempre revalida elegibilidade, saldo e janela, e não confia na prévia.
- Passo 11: o resgate aceito é `202`, com o estado `ACEITA_PENDENTE_LIQUIDACAO`, igual ao da aplicação.
- Passos 14 e 15: em carência, a tentativa devolve `409 PRODUTO_EM_CARENCIA`, com o próximo passo e a data de liberação, e não cria solicitação.
- Passo 16: o resgate parcial não excede o saldo elegível nem deixa residual abaixo do mínimo sem regra explícita.

### 3.4 Cancelar e a corrida com a liquidação

O cancelamento vale até as 17:59, e só para a solicitação que ainda não liquidou. Cancelar e liquidar disputam uma transição atômica no servidor: quem gravar primeiro vence, sem estado intermediário visível.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant API as API v2
    participant Modelo as Modelo canônico
    participant Core as Core e liquidação
    Cooperado->>Canal: Pede para cancelar a solicitação pendente
    Note over Canal,API: O cancelamento usa o idSolicitacao do 202<br/>(o idOperacao só existe depois da liquidação)
    par Pedido de cancelamento
        Canal->>API: POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento<br/>Idempotency-Key e X-Correlation-Id
        API->>Modelo: Tenta gravar CANCELADA se ainda não liquidou
    and Liquidação no mesmo instante
        Core->>Modelo: Evento de liquidação
    end
    Note over API,Modelo: Transição atômica:<br/>quem gravar primeiro vence
    alt O cancelamento gravou primeiro
        Modelo-->>API: CANCELADA
        API-->>Canal: 200 CANCELAMENTO_EFETIVADO com estado CANCELADA e podeCancelar false
        Canal-->>Cooperado: Cancelado antes da liquidação, e o valor volta para a conta
    else A liquidação gravou primeiro
        Modelo-->>API: LIQUIDADA_PENDENTE_POSICAO (ou ATIVA, se já posicionada)
        API-->>Canal: 409 SOLICITACAO_JA_LIQUIDADA com estadoFinal LIQUIDADA_PENDENTE_POSICAO<br/>em resultado e proximoPasso SOLICITAR_RESGATE_CONFORME_CARENCIA
        Canal-->>Cooperado: Recusado, com motivo, e o caminho passa a ser o resgate
        Note over API,Canal: Aplicação liquidada: LIQUIDADA_PENDENTE_POSICAO e depois ATIVA.<br/>Resgate liquidado: LIQUIDADA
    else Fora da janela ou estado incompatível
        API-->>Canal: 409 FORA_DA_JANELA ou ESTADO_INCOMPATIVEL
        Canal-->>Cooperado: Mostra a janela, o estado atual e o próximo passo seguro
    end
```

**O que o back-end precisa garantir**

- Passo 2: o cancelamento é `POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento` e exige `Idempotency-Key`. O `idSolicitacao` nasce no aceite; o `idOperacao` só existe depois da liquidação, por isso não vai no caminho.
- Passos 3 a 5 (o cancelamento e a liquidação ao mesmo tempo): a corrida é decidida por uma transição de estado atômica ou protegida por versão; não existe dupla efetivação.
- Passos 6 e 7: `200 CANCELAMENTO_EFETIVADO` com `CANCELADA` e `podeCancelar: false`; a linha do tempo registra o cancelamento.
- Passos 9 e 10: `409 SOLICITACAO_JA_LIQUIDADA` é a única exceção ao `resultado: null`; o `resultado` traz o estado final, para o canal encerrar a corrida sem nova consulta. Numa aplicação o estado é `LIQUIDADA_PENDENTE_POSICAO` (ou `ATIVA`, se já posicionada), como na máquina de estados da aplicação; num resgate, `LIQUIDADA`.
- Passos 11 e 12: `FORA_DA_JANELA` e `ESTADO_INCOMPATIVEL` não alteram a solicitação.
- Toda resposta de solicitação informa `estado`, `podeCancelar` e `prazoCancelamento`. A regra 17h × 17:59 é premissa a validar com o dono da liquidação (`documentacao-tecnica-api.md`, seção 7).

### 3.5 Falha e nova tentativa segura

Uma falha técnica leva a `FALHOU`, e a nova tentativa usa a mesma chave de idempotência. Erro conhecido sempre traz motivo e próximo passo; nunca vira erro genérico.

```mermaid
sequenceDiagram
    autonumber
    participant Canal as Canal digital
    participant API as API v2
    participant Modelo as Modelo canônico
    participant Core as Core e liquidação
    Canal->>API: POST /api/v2/titulos/aplicar<br/>Idempotency-Key e X-Correlation-Id
    API->>Core: Valida e registra a solicitação
    alt Falha técnica ou operacional
        Core-->>API: Falha
        API->>Modelo: Grava o estado FALHOU com o idCorrelacao
        API-->>Canal: 503 SERVICO_INDISPONIVEL com podeTentarNovamente true
        Note over Canal,API: Mesma Idempotency-Key e motivo ao cooperado
        loop Nova tentativa segura
            Canal->>API: POST com o mesmo payload e a mesma chave
            API->>Modelo: FALHOU volta para EM_VALIDACAO
            API->>Core: Valida de novo
            Core-->>API: Aceite
            API-->>Canal: 202 SOLICITACAO_ACEITA, a mesma solicitação e sem duplicar
        end
    else Regra impede
        API-->>Canal: 422 SALDO_INSUFICIENTE ou ABAIXO_DO_MINIMO com o próximo passo
    else Mesma chave com payload diferente
        API-->>Canal: 409 CHAVE_IDEMPOTENCIA_REUTILIZADA
    else Limite de requisições
        API-->>Canal: 429 MUITAS_REQUISICOES com Retry-After
        Note over API,Canal: Retry-After: segundos até a nova tentativa (P14)
    end
    opt Timeout sem resposta e identificador conhecido
        Canal->>API: GET /api/v2/solicitacoes/{idSolicitacao}
        API-->>Canal: 200 com o estado atual da solicitação
    end
```

**O que o back-end precisa garantir**

- Passo 4: a falha grava `FALHOU` com `idCorrelacao`, e o estado fica acompanhável (não é beco sem saída).
- Passo 5: o `503 SERVICO_INDISPONIVEL` traz `podeTentarNovamente` explícito; `ERRO_GENERICO` só como último recurso, com correlação e alerta operacional.
- Passos 6 a 10: o retry usa a mesma `Idempotency-Key` e volta de `FALHOU` para `EM_VALIDACAO` só por nova tentativa segura e idempotente; a resposta é a mesma solicitação, sem segunda movimentação.
- Passo 11: regra de negócio é `422`, com motivo e próximo passo no envelope.
- Passo 12: a mesma chave com outro payload devolve `409 CHAVE_IDEMPOTENCIA_REUTILIZADA`.
- Passo 13: `429 MUITAS_REQUISICOES` pede backoff com `Retry-After`; o retry continua idempotente. O cabeçalho `Retry-After` faz parte da resposta `429` no contrato (CA-US5-06 e `P14`); os limites são o `P14`, ainda sem confirmação.
- Passos 14 e 15: em timeout, o canal confirma o desfecho pela consulta da solicitação, e não envia uma nova aplicação.

### 3.6 Plano B: o core não envia eventos

Gatilho: na DoR da Onda 1, o core e a liquidação não confirmam, com dono e prazo, os eventos de aceite, liquidação, rejeição e falha. A API registra o pedido na borda com a fase mínima, e o desfecho é fechado por conciliação com `MOVIMENTO` e `POSICAO`.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant API as API v2
    participant Modelo as Modelo canônico
    participant Core as Core e liquidação
    participant Dados as Dados (POSICAO e MOVIMENTO)
    Note over API,Core: Decisão de produto, arquitetura e core registrada antes de codificar a US2
    Cooperado->>Canal: Confirma a aplicação
    Canal->>API: POST /api/v2/titulos/aplicar<br/>Idempotency-Key e X-Correlation-Id
    API->>Modelo: Registra a solicitação na borda com o estado mínimo e a previsão
    API-->>Canal: 202 SOLICITACAO_ACEITA com estado ACEITA_PENDENTE_LIQUIDACAO
    Canal-->>Cooperado: Aplicação aceita e pendente, sem ficar invisível
    Core->>Dados: Liquida e reflete em MOVIMENTO e POSICAO (sem evento para a API)
    API->>Dados: Concilia depois da janela de liquidação
    Dados-->>API: Movimento e posição correspondentes, ou ausência deles
    alt Movimento e posição correspondem
        API->>Modelo: Fecha o desfecho como liquidado<br/>(estado final conforme a máquina da aplicação)
    else Ausência depois da janela
        API->>Modelo: Marca FALHOU (MOVIMENTO_NAO_CONFIRMADO, não retentável)<br/>e o idCorrelacao
        Note over API,Modelo: Alerta operacional e nunca sucesso presumido
    end
    Canal->>API: GET /api/v2/solicitacoes/{idSolicitacao}
    API-->>Canal: 200 com o estado atual da solicitação<br/>(ou FALHOU com MOVIMENTO_NAO_CONFIRMADO em mensagens)
```

**O que o back-end precisa garantir**

- Nota inicial: o gatilho é uma decisão registrada antes de codificar a US2; não é descoberta no meio da onda.
- Passos 4 e 5: o aceite continua visível, com a previsão; `podeCancelar` significa dentro da janela e sem evidência de liquidação, com confirmação pelo desfecho.
- Passos 6 a 9: sem evento do core, a conciliação com `MOVIMENTO` e `POSICAO` fecha o desfecho; movimento e posição correspondentes levam ao desfecho liquidado, com o estado final da máquina da aplicação (`LIQUIDADA_PENDENTE_POSICAO` e depois `ATIVA`).
- Passo 10: a ausência de movimento depois da janela não cria estado novo: a solicitação segue em `FALHOU`, com o código `MOVIMENTO_NAO_CONFIRMADO` (proposto) em `mensagens[]`, alerta operacional e trilha com `idCorrelacao`, e nunca vira sucesso presumido. Esse `FALHOU` não é retentável: aguarda conciliação (`podeTentarNovamente: false`), para não duplicar uma aplicação que pode ter liquidado.
- Passos 11 e 12: o canal consulta o estado pela solicitação. Neste cenário não há estados intermediários finos nem linha do tempo completa; os estados finos voltam quando houver eventos do core, sem redesenhar o contrato.

### 3.7 Liquidação e conciliação

A liquidação ocorre até as 17h ou na próxima janela. A posição só é publicada como confiável depois de conciliada; a carga é D1, e o D0 só entra se o `T03` provar viabilidade, sem promessa de tempo real.

```mermaid
sequenceDiagram
    autonumber
    participant Core as Core e liquidação
    participant API as API v2
    participant Modelo as Modelo canônico
    participant Dados as Dados (POSICAO e MOVIMENTO)
    participant Cache as Cache com data-base
    Note over Core,API: Liquida até as 17h<br/>ou na próxima janela
    Core->>API: Evento de liquidação
    API->>Modelo: Transição atômica para LIQUIDADA_PENDENTE_POSICAO
    API->>Cache: Invalida por evento o que foi afetado
    Note over Dados,Cache: Carga D1. D0 só se o T03 provar,<br/>sem promessa de tempo real
    Dados->>Modelo: Carga atualiza POSICAO e MOVIMENTO
    Note over Modelo,Dados: Concilia posição, movimento,<br/>liquidação e conta (tolerância P09)
    alt Conferiu sem divergência
        Modelo->>API: Posição conciliada com dataBase
        API->>Modelo: Estado ATIVA
        API->>Cache: Publica a posição e invalida o cache afetado
    else Divergência ou falha de carga
        Modelo->>API: Divergência acima da tolerância ou falha de carga
        API->>Modelo: Estado FALHOU com o idCorrelacao e a trilha<br/>(aguarda conciliação, sem retry)
        Note over API,Modelo: Posição não exibida como certa<br/>e alerta para a operação
        Core->>Modelo: Correção ou reprocessamento
        Note over Modelo: Concilia de novo
    end
    Note over API,Modelo: Mede a idade do dado<br/>servido por endpoint
    opt Idade acima do limite P03
        API->>Cache: situacaoDataFreshness DEFASADO com dataBase visível
        Note over API,Cache: Degradação transparente e alerta operacional
    end
```

**O que o back-end precisa garantir**

- Nota inicial e passo 1: a liquidação é até as 17h ou na próxima janela; fim de semana e feriado mostram a próxima janela e a previsão, sem invisibilidade.
- Passo 2: a transição é atômica (a mesma da corrida com o cancelamento).
- Passo 3: a invalidação do cache é por evento, e o estado da solicitação não fica preso em cache defasado.
- Passo 4: a carga é D1, com data-base explícita. D0 só entra se o `T03` provar janela, origem, reprocessamento e horário de conclusão (a pendência está em `tradeoff-backlog.md`, seção 3).
- Nota depois do passo 4: a conciliação confere `POSICAO`, `MOVIMENTO`, liquidação e conta, com a tolerância `P09`.
- Passos 5 a 7: só depois de conciliar a operação vai de `LIQUIDADA_PENDENTE_POSICAO` para `ATIVA`, e o cache é publicado com a data-base.
- Passos 8 a 10: divergência ou falha de carga levam a `FALHOU` (aguarda conciliação, sem retry, como na máquina de estados da aplicação), com trilha e alerta; o dado não é exibido como certo, e a correção volta à conciliação.
- Passo 11: a idade do dado é medida por endpoint, e acima do limite do `P03` a resposta traz `DEFASADO`, com a data-base visível.

### 3.8 Suporte e cooperativa leem a mesma linha do tempo

O atendimento recebe o `idSolicitacao` (por exemplo, do canal ou do cooperado) e consulta a mesma linha do tempo que o canal mostra, pela API. O `idCorrelacao` serve para rastrear os logs de ponta a ponta; ele não é filtro de nenhuma consulta da API.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant Suporte as Suporte e cooperativa
    participant API as API v2
    participant Modelo as Modelo canônico
    Cooperado->>Suporte: Contata o atendimento e informa o idSolicitacao
    Suporte->>API: GET /api/v2/solicitacoes/{idSolicitacao}<br/>Authorization e X-Correlation-Id
    API-->>Suporte: 200 com estado, idOperacao, podeCancelar e prazoCancelamento
    Note over Suporte,API: O idOperacao aparece quando a operação já existe<br/>(a linha do tempo usa o idSolicitacao)
    Suporte->>API: GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo
    API->>Modelo: Lê os estados e os eventos da solicitação
    Modelo-->>API: Eventos de transição
    API-->>Suporte: 200 com estadoAtual (LIQUIDADA no resgate liquidado) e eventos (estado, dataHora, previsaoLiquidacao e descricao)
    Suporte->>API: GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes
    API-->>Suporte: 200 com as movimentações, filtrosAplicados, proximoCursor e dataBase
    Note over Suporte,API: O mesmo contrato do canal, com a mesma data-base e o mesmo estado
    Canal->>API: GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo
    API-->>Canal: 200 com a mesma linha do tempo
    Suporte-->>Cooperado: Explica o estado, o motivo e o próximo passo
```

**O que o back-end precisa garantir**

- Passos 2 e 3: o suporte localiza a solicitação pelo `idSolicitacao` e vê o mesmo `estado`, `podeCancelar` e `prazoCancelamento` do canal. Não existe busca por correlação na API.
- Passos 4 a 6: a linha do tempo é da solicitação (`GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo`), é persistência nova e não dá para reconstruí-la de `POSICAO` e `MOVIMENTO`; cada transição é um evento com `dataHora`. O `idOperacao` aparece na resposta quando a operação já existe. Num resgate liquidado, o `estadoAtual` é `LIQUIDADA`.
- Passos 8 e 9: o histórico traz a mesma `dataBase` e ecoa `filtrosAplicados`, e o suporte vê o que o cooperado vê.
- Passos 10 e 11: canal e suporte leem o mesmo contrato; não há consulta manual nem investigação fora da API.
- O `X-Correlation-Id` liga canal, API, core e suporte nos logs, e o `idCorrelacao` volta na resposta. O escopo do token do suporte é uma premissa a validar (`documentacao-tecnica-api.md`, seção 3).

### 3.9 Comparar títulos

O cooperado compara RDC, LCI e LCA antes de aplicar. O catálogo vem de cache (TTL de 300 s, `P02`) e a elegibilidade é aplicada ao contexto do cooperado, que não é cacheado junto. Título fora de oferta para todos é omitido; título sem elegibilidade aparece desabilitado, com o motivo.

```mermaid
sequenceDiagram
    autonumber
    actor Cooperado
    participant Canal as Canal digital
    participant API as API v2
    participant Cache as Cache com data-base
    participant Catalogo as Catálogo de títulos e regras
    participant Modelo as Modelo canônico
    Cooperado->>Canal: Abre a comparação de RDC, LCI e LCA
    Canal->>API: POST /api/v2/titulos/disponiveis<br/>idCliente, numCooperativa e numConta (P15)
    API->>Cache: Busca o catálogo (TTL de 300 s, P02)
    alt Catálogo válido em cache
        Cache-->>API: Catálogo com dataBase e versaoRegra
    else Cache vazio, vencido ou invalidado
        API->>Catalogo: Lê títulos, regra, tributação (P17), custos e garantia (P16)
        Catalogo-->>API: Títulos de RDC, LCI e LCA
        API->>Cache: Grava o catálogo com dataBase
    end
    API->>Modelo: Aplica a elegibilidade e as regras ao contexto do cooperado
    Modelo-->>API: elegivel e motivoNaoElegivel por título
    API-->>Canal: 200 OPERACAO_CONCLUIDA com titulos (cada um com regraTributariaId e versaoRegra), dataBase,<br/>idadeDadoSegundos e situacaoDataFreshness
    Note over API,Canal: Fora de oferta para todos: omitido do catálogo
    alt Título elegível
        Canal-->>Cooperado: Mostra os campos comparáveis lado a lado
    else Não elegível para o cooperado
        Canal-->>Cooperado: Mostra o título desabilitado, com o motivo, sem ação de aplicar
    end
    Cooperado->>Canal: Escolhe um título e informa o valor
    Canal->>API: POST /api/v2/titulos/aplicar/pre-validacao<br/>idTitulo e valor
    API-->>Canal: 200 com carência, vencimento, regraTributariaId e a mesma versaoRegra do catálogo
    opt Catálogo indisponível ou título inexistente
        API-->>Canal: 503 SERVICO_INDISPONIVEL ou 400 PRODUTO_INVALIDO
    end
```

**O que o back-end precisa garantir**

- Passo 2: o método e o corpo da consulta são os do `P15` (decidido): `POST` com `idCliente`, `numCooperativa` e `numConta`; o contexto torna `elegivel` explícito.
- Passos 3 a 7: o catálogo tem `dataBase` e cada título traz a `versaoRegra` (CA-US6-06); conteúdo vencido é marcado como desatualizado e nunca servido como atual (`P02`).
- Passo 5: a tributação vem por título, com `regraTributariaId` e a regra da data de emissão (`P17`); a ressalva de lei pendente de regulamentação aparece com a data de consulta. A garantia (`tipo`, `limite` e `observacao`) vem do `P16`, ainda sem confirmação, e nenhum valor é inventado.
- Passos 8 e 9: a elegibilidade vem do modelo canônico ("Elegibilidade e regras"), derivada do contexto do cooperado e da cooperativa, e por isso fica fora do cache do catálogo.
- Passo 10: a resposta traz `dataBase`, `idadeDadoSegundos` e `situacaoDataFreshness`; o catálogo defasado é rotulado.
- Passo 12: o título não elegível vem com motivo (por exemplo, `TITULO_INDISPONIVEL_NA_COOPERATIVA`) e sem ação de aplicar.
- Passos 13 a 15: a prévia da US4 devolve a `regraTributariaId` e a mesma `versaoRegra` do catálogo (carência, vencimento, tributação e garantia), sem divergência.
- Passo 16: catálogo indisponível devolve `503 SERVICO_INDISPONIVEL` e o canal não mostra catálogo velho como atual; título inexistente na prévia devolve `400 PRODUTO_INVALIDO` (código no OpenAPI e na matriz de erros).

### Decisões de contrato fechadas nesta revisão

A v2 é uma proposta nossa, ainda não publicada (`api/changelog-api-renda-fixa.md`), então estas lacunas foram fechadas alterando o contrato. As mudanças estão no OpenAPI, no Swagger, na collection, na documentação técnica e no changelog.

1. **Id no caminho.** Cancelamento e linha do tempo passaram para a solicitação, que nasce com `idSolicitacao`: `POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento` e `GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo`. As rotas foram movidas (não duplicadas) e as 11 operações continuam. O `idOperacao` segue nas respostas quando existir e em `GET /api/v2/operacoes/{idOperacao}/detalhes`.
2. **Estado no exemplo do `409`.** Aplicação liquidada traz `LIQUIDADA_PENDENTE_POSICAO` (ou `ATIVA`, se já posicionada); `LIQUIDADA` é do resgate.
3. **`Retry-After`.** Cabeçalho da resposta `429` no OpenAPI e na documentação técnica; o limite é o `P14`.
4. **Plano B.** Sem estado novo: a solicitação segue em `FALHOU` com o código `MOVIMENTO_NAO_CONFIRMADO` (proposto) e alerta operacional.
5. **Prévia de resgate em carência.** O `200` com `elegivel: false` traz `PRODUTO_EM_CARENCIA` e `dataLiberacao` em `mensagens[]`.
6. **Cache condicional.** `ETag` nas leituras de posição, detalhe e movimentações e `304 Not Modified` sem corpo quando o `If-None-Match` coincide; o algoritmo do `ETag` não é especificado.
7. **`PRODUTO_INVALIDO`.** `400` incluído no OpenAPI e na matriz de erros (título inexistente na pré-validação).
8. **`versaoRegra`.** Campo em `titulos/disponiveis` e nas duas pré-validações; os valores de exemplo são ilustrativos.
9. **Ajustes do dono do contrato (texto dele prevalece).** `estadoPosicao` na posição, eixo distinto de `situacaoDataFreshness`; histórico com filtros completos e `filtrosAplicados`; prévia de aplicação abaixo do mínimo como `200` com `elegivel: false` e `ABAIXO_DO_MINIMO` (`valorMinimo` e `valorFaltante`), com `422` só na tentativa; `regraTributariaId` nas prévias; `LIQUIDADA` em `estadoAtual` do resgate liquidado.

### Pontos que continuam em aberto

1. **Escopo do token do suporte.** Premissa a validar (`documentacao-tecnica-api.md`, seção 3). Dono: segurança.
2. **Nome do código do Plano B.** `MOVIMENTO_NAO_CONFIRMADO` é proposto e precisa ser confirmado com produto e suporte.
3. **Formato de `versaoRegra`.** Definido pelo dono do cadastro de regras do produto (produto e compliance); o contrato só exige que a prévia use a mesma versão do catálogo.
4. **Plano B não retentável.** O dono do contrato deve confirmar que `FALHOU` com `MOVIMENTO_NAO_CONFIRMADO` não é retentável (aguarda conciliação, `podeTentarNovamente: false`), para não duplicar uma aplicação que pode ter liquidado. A mesma regra vale para `FALHOU` depois da liquidação (`epicos-historias.md`, máquina de estados da aplicação).
5. **Limite do `429`.** O valor do limite e do `Retry-After` é o `P14`, ainda sem confirmação (dono: segurança e arquitetura).

---

## 4. Pacote mínimo para este case

Para não transformar o case em documentação infinita, o pacote mais importante é:

| Prioridade | Documento/diagrama | Por que importa aqui |
|---:|---|---|
| 1 | Mapa causal + service blueprint | Mostra que a dor nasce de dado, estado, regra e operação, não só da tela |
| 2 | Arquitetura conceitual | Mostra onde a posição confiável nasce e quem consome |
| 3 | Máquinas de estados | Define aplicação/resgate pendente, liquidado, rejeitado, falho e cancelado |
| 4 | Diagramas de sequência ([seção 3](#3-diagramas-de-sequência-do-case)) | Mostram ação, liquidação até as 17h, carga, conciliação e visibilidade, com o contrato da API |
| 5 | Modelo de dados/ERD conceitual | Liga operação, posição, movimentação, solicitação e evento de estado |
| 6 | Contrato de API e erros | Traduz a solução para back-end e canais sem erro genérico |
| 7 | Matriz de regras e cálculos | Protege líquido, imposto, carência e elegibilidade |
| 8 | Validação, rollout e observabilidade | Prova efeito e controla risco financeiro/operacional |

---

## 5. O que entra agora e o que entra depois

### Agora, na etapa de restrições e solução priorizada

Faz sentido desenhar:

- service blueprint;
- mapa causal;
- Opportunity Solution Tree;
- arquitetura conceitual;
- máquinas de estados;
- linha do tempo de liquidação e visibilidade.

Esses diagramas ajudam a decidir e a delimitar a solução. Eles não são enfeite: mostram mecanismo, responsabilidade, estado e dependência.

### Na etapa de validação

Faz sentido desenhar:

- árvore de métricas;
- hipóteses e experimentos;
- guardrails e sinais de alerta;
- desenho de piloto e rollout.

### Na etapa de fluxograma

Faz sentido desenhar:

- fluxo ponta a ponta do cooperado;
- decisões e exceções;
- sequência entre canal, API, core, liquidação e posição;
- estados visíveis em cada passo.

### Na etapa de épicos e histórias

Faz sentido detalhar:

- épicos por capacidade;
- histórias com critérios de aceite;
- contrato de API e erros;
- regras e cálculos;
- testes e observabilidade por história.

### Na etapa de trade-off do backlog

Faz sentido desenhar:

- mapa de dependências do backlog;
- sequência de fatias;
- o que entra, o que sai e o que é adiado;
- risco de auditoria e capacidade do trimestre.

---

## 6. Regra prática

Use diagrama quando a informação tiver **relação, fluxo, estado, tempo ou dependência**.

Use tabela quando a informação tiver **comparação, inventário, regra combinatória ou detalhe auditável**.

Use texto quando for necessário explicar **decisão, premissa, risco ou trade-off**.

A entrega forte combina os três: o diagrama mostra a estrutura, a tabela detalha e o texto justifica a decisão.
