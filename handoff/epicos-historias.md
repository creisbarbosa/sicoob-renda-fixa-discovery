# Épicos e histórias — Renda Fixa

> **Antes de ler:** Este documento é para quem vai construir e testar. Ele divide a solução em 3 épicos (grandes blocos) e 7 histórias (pedaços entregáveis), e cada história tem critérios de aceite no formato Dado/Quando/Então: situação inicial, ação e resultado esperado. Quem só quer entender a decisão pode ler a visão geral e pular o detalhe. Termos no [glossário](../entrega/glossario.md).

Etapa 6 · 3 épicos · 7 histórias de usuário · detalhamento para handoff de desenvolvimento · padrão de escrita, DoR e DoD por US

## Sumário

- [Visão geral e escopo desta etapa](#visão-geral-e-escopo-desta-etapa)
- [Padrão de escrita das US, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod)
  - [Anatomia obrigatória de cada US](#anatomia-obrigatória-de-cada-us)
  - [INVEST — incluindo a decisão de manter as US amplas](#invest--incluindo-a-decisão-de-manter-as-us-amplas)
  - [Regras de escrita dos critérios de aceite](#regras-de-escrita-dos-critérios-de-aceite)
  - [Definition of Ready (DoR) — antes de codificar](#definition-of-ready-dor--antes-de-codificar)
  - [Definition of Done (DoD) — para considerar entregue](#definition-of-done-dod--para-considerar-entregue)
- [Parâmetros, valores propostos e TBDs com dono](#parâmetros-valores-propostos-e-tbds-com-dono)
- [Mapa de épicos, histórias e dependências](#mapa-de-épicos-histórias-e-dependências)
- [Origem dos dados por US e faseamento](#origem-dos-dados-por-us-e-faseamento)
- [Arquitetura e service blueprint resumidos](#arquitetura-e-service-blueprint-resumidos)
- [Máquinas de estado](#máquinas-de-estado)
  - [Aplicação](#aplicação)
  - [Resgate e cancelamento](#resgate-e-cancelamento)
  - [Posição, data freshness e conciliação](#posição-data-freshness-e-conciliação)
- [Sequência ponta a ponta e linha do tempo de visibilidade](#sequência-ponta-a-ponta-e-linha-do-tempo-de-visibilidade)
- [E1 — Acompanhar o investimento](#e1--acompanhar-o-investimento)
  - [Objetivo](#objetivo)
  - [Problema e evidência](#problema-e-evidência)
  - [Escopo](#escopo)
  - [Não escopo](#não-escopo)
  - [Histórias deste épico](#histórias-deste-épico)
  - [Dependências](#dependências)
  - [Métricas e guardrails](#métricas-e-guardrails)
  - [Definition of Ready (DoR) do épico](#definition-of-ready-dor-do-épico)
  - [Definition of Done (DoD) do épico](#definition-of-done-dod-do-épico)
  - [US1 — Posição completa consolidada e por operação (E1)](#us1--posição-completa-consolidada-e-por-operação-e1)
  - [US2 — Estado e linha do tempo da solicitação (E1)](#us2--estado-e-linha-do-tempo-da-solicitação-e1)
  - [US3 — Histórico consolidado de movimentações (E1)](#us3--histórico-consolidado-de-movimentações-e1)
- [E2 — Movimentar com regra clara](#e2--movimentar-com-regra-clara)
  - [Objetivo](#objetivo-1)
  - [Problema e evidência](#problema-e-evidência-1)
  - [Escopo](#escopo-1)
  - [Não escopo](#não-escopo-1)
  - [Histórias deste épico](#histórias-deste-épico-1)
  - [Dependências](#dependências-1)
  - [Métricas e guardrails](#métricas-e-guardrails-1)
  - [Definition of Ready (DoR) do épico](#definition-of-ready-dor-do-épico-1)
  - [Definition of Done (DoD) do épico](#definition-of-done-dod-do-épico-1)
  - [US4 — Prévia de elegibilidade e consequência antes de confirmar (E2)](#us4--prévia-de-elegibilidade-e-consequência-antes-de-confirmar-e2)
  - [US5 — Bloqueio e falha com motivo e próximo passo (E2)](#us5--bloqueio-e-falha-com-motivo-e-próximo-passo-e2)
- [E3 — Decidir e confiar no dado](#e3--decidir-e-confiar-no-dado)
  - [Objetivo](#objetivo-2)
  - [Problema e evidência](#problema-e-evidência-2)
  - [Escopo](#escopo-2)
  - [Não escopo](#não-escopo-2)
  - [Histórias deste épico](#histórias-deste-épico-2)
  - [Dependências](#dependências-2)
  - [Métricas e guardrails](#métricas-e-guardrails-2)
  - [Definition of Ready (DoR) do épico](#definition-of-ready-dor-do-épico-2)
  - [Definition of Done (DoD) do épico](#definition-of-done-dod-do-épico-2)
  - [US6 — Comparar RDC, LCI e LCA além da taxa bruta (E3)](#us6--comparar-rdc-lci-e-lca-além-da-taxa-bruta-e3)
  - [US7 — Data freshness, conciliação e rastreabilidade do dado (E3)](#us7--data-freshness-conciliação-e-rastreabilidade-do-dado-e3)
- [Contrato comum da API — princípios, convenções e erros](#contrato-comum-da-api--princípios-convenções-e-erros)
  - [Princípios](#princípios)
  - [Headers, autenticação e convenções](#headers-autenticação-e-convenções)
  - [Envelope de erro — exemplo](#envelope-de-erro--exemplo)
  - [Taxonomia mínima de erros](#taxonomia-mínima-de-erros)
  - [De-para com as APIs do case](#de-para-com-as-apis-do-case)
  - [Impactos positivos e regulatórios](#impactos-positivos-e-regulatórios)
- [Dependências, validação, DoR e DoD](#dependências-validação-dor-e-dod)
  - [Validação antes de escalar](#validação-antes-de-escalar)
  - [Definition of Ready (DoR) — checklist de handoff antes de codificar](#definition-of-ready-dor--checklist-de-handoff-antes-de-codificar)
- [Conclusão](#conclusão)

## Visão geral e escopo desta etapa

Detalhar os **3 épicos e as 7 histórias de usuário amplas** da solução priorizada — **posição confiável e acompanhável de renda fixa** (RDC, LCI e LCA) — com máquinas de estado e fluxos Mermaid de tudo o que será promovido, para o handoff à equipe de desenvolvimento ser o mais completo possível sem dividir o backlog em tarefas pequenas demais.

História de usuário aqui é resultado entregável e testável. A quebra em tarefas técnicas — endpoint, tabela, job, cache, tela, teste — é do TL com o time, no refinamento. Critério de aceite não vira história nova. D0, cache, performance, simulador e prateleira entram como componente, evolução ou demanda concorrente no trade-off, não como épico novo.

O princípio da solução: **antes de pedir mais dinheiro ao cooperado, o sistema precisa provar, de forma contínua e compreensível, onde está o dinheiro que ele já investiu** — estado, bruto e líquido, impostos, vencimento, carência, elegibilidade, histórico, data-base e erro explicável. A solução não muda a natureza do produto: se a LCI está em carência, continua em carência; se a liquidação ocorre até as 17h, continua nesse prazo. O que muda é regra, estado, previsão e consequência ficarem visíveis. Data freshness — há quanto tempo o dado foi atualizado — é medido pela idade/defasagem do dado (data age/lag) e exibido sempre com data-base.

Fontes deste detalhamento: `restricoes-solucao-priorizada.md`, `fluxograma-solucao.md`, `documentacao-tecnica-api.md` e `validacao-solucao.md`. A ordenação e o trade-off com o backlog trimestral estão em `tradeoff-backlog.md`.

## Padrão de escrita das US, DoR e DoD

Este é o padrão que as 7 histórias seguem neste documento. Ele existe para o handoff ser testável sem transformar critério de aceite em história nova nem história em lista de tasks.

### Anatomia obrigatória de cada US

- [ ] **História** em Como / Quero / Para, com persona nomeada e valor verificável — não “melhorar a experiência” solto.
- [ ] **Ficha de qualidade:** tamanho/INVEST, fatiamento sugerido para sprint, DoR específico (TBDs bloqueantes) e dependências.
- [ ] **Contexto e regras de negócio** mensuráveis: regra com número, estado, código ou parâmetro (`Pnn`), nunca só “rápido”, “curto” ou “adequado”.
- [ ] **Fluxo Mermaid** principal e exceções, com os mesmos nomes de estado das máquinas de estado.
- [ ] **Critérios de aceite numerados** (`CA-USn-nn`) em Dado/Quando/Então, cobrindo caminho feliz, negativo, borda, autorização e degradação.
- [ ] **Exemplos e valores de borda** com entrada e resultado esperado, para QA não precisar inventar o caso limite.
- [ ] **Contrato de API, campos e erros semânticos** em `/api/v2`, preservando os recursos do case (exceto o cancelamento).
- [ ] **Requisitos não funcionais** (performance/data freshness, segurança/privacidade, acessibilidade, degradação), observabilidade e riscos.
- [ ] **Matriz critério → teste** e **DoD da US** com evidência esperada.

### INVEST — incluindo a decisão de manter as US amplas

| Critério INVEST | Como está nestas 7 US | Decisão / consequência |
| --- | --- | --- |
| **I** — Independente | Dependências existem e estão explicitadas (US7 sustenta US1/US3; taxonomia da Onda 0 alimenta US4/US5; regra do título via `T06`/catálogo essencial alimenta US4/US6). | Não fingir independência: dependência entra na ficha e na DoR de cada US. |
| **N** — Negociável | Regras, contrato e estados são proposta de handoff a fechar com core, arquitetura, compliance e canais. | Negociável é o *como*; valor, guardrails e comportamento observável não somem no refinamento. |
| **V** — Valiosa | Cada US declara persona e valor no formato Como/Quero/Para; US7 declara valor operacional (suporte/operação). | Fatia de sprint também precisa entregar valor observável, não só camada técnica. |
| **E** — Estimável | Estimável só depois de fechar os TBDs bloqueantes da ficha e da tabela de parâmetros. | US com TBD bloqueante aberto não entra em sprint; estimativa antes disso é chute sinalizado. |
| **S** — Pequena | **Não são pequenas para uma sprint — decisão consciente.** São amplas para o trade-off trimestral não ser distorcido por backlog inflado. | No refinamento, cada US é fatiada em entregas verticais (sugestão na ficha); a quebra em tasks é do TL com o time. |
| **T** — Testável | Critérios numerados `CA-USn-nn` em Dado/Quando/Então, exemplos de borda e matriz critério → teste. | Critério sem teste ou roteiro de homologação não conta como pronto (DoD). |

### Regras de escrita dos critérios de aceite

- [ ] Um comportamento observável por critério; se o Então tem duas saídas possíveis (“aparece ou é omitido”), o critério está errado e precisa de decisão — a US6 foi corrigida assim.
- [ ] Dado descreve estado inicial reproduzível (produto, estado, data/hora, fuso `America/Sao_Paulo`); Quando é a ação; Então é resultado observável no canal, na API ou na operação.
- [ ] Termo vago só entra se apontar para parâmetro numerado: “de imediato” virou `P01`, “TTL curto” virou `P02`, “limite máximo” virou `P05`.
- [ ] Valor proposto não é SLA vigente: está marcado **proposto** com dono para confirmar. **TBD bloqueante** impede a US de entrar em sprint.
- [ ] Todo critério aparece na matriz critério → teste da própria US, com tipo de teste e evidência.

### Definition of Ready (DoR) — antes de codificar

Uma US está **ready** quando todos os itens abaixo estão fechados ou têm dono e data de decisão anteriores ao início da sprint. TBD bloqueante aberto = não ready, sem exceção silenciosa.

- [ ] Problema, evidência, persona, valor, escopo e não escopo escritos; dependências com dono nomeado (core, liquidação, cálculo, canal, suporte, compliance).
- [ ] Regras e estados fechados com o core: transições permitidas/proibidas, concorrência (ex.: cancelamento × liquidação) e fonte da verdade de posição, movimento, estado e cálculo.
- [ ] Origem de cada campo confirmada na [matriz de origem dos dados](../api/documentacao-tecnica-api.md#9-origem-dos-dados-e-faseamento): o que já existe em `POSICAO`/`MOVIMENTO`, o que é derivado, o que vem de fonte externa com dono e o que exige persistência nova. Para US2, o gatilho do fallback de estado registrado na borda está decidido antes de codificar.
- [ ] Contrato `/api/v2`, campos, envelope e taxonomia de erros revisados com arquitetura; exemplos de requisição/resposta conferíveis.
- [ ] Critérios `CA-USn-nn`, exemplos de borda e matriz de testes revisados por QA; massa de teste/homologação disponível (produtos, carências, feriados, divergência injetável).
- [ ] Parâmetros `Pnn` da US confirmados ou com TBD bloqueante resolvido; textos de garantia, custo, imposto e erro aprovados por produto/compliance/suporte.
- [ ] Requisitos não funcionais e instrumentação definidos: latência/data freshness, autorização, acessibilidade, métricas, alertas e runbook.
- [ ] Fatiamento para sprint combinado com o TL sem virar task: cada fatia entrega valor observável e mantém os critérios rastreáveis.

### Definition of Done (DoD) — para considerar entregue

Vale para toda US, além da DoD específica escrita dentro de cada uma. “Código mergeado” sozinho não é done.

- [ ] Todos os critérios `CA-USn-nn` verdes em teste automatizado ou roteiro de homologação registrado, incluindo negativos, bordas e autorização.
- [ ] Contrato e erros publicados no Swagger/collection; compatibilidade `/api/v2` verificada com os canais consumidores.
- [ ] Canal exibe estado, valores, datas e erro na linguagem combinada, com acessibilidade `P11` verificada (foco, leitor de tela, não só cor).
- [ ] Segurança e privacidade revisadas: autorização por cooperado/conta/cooperativa/operação, minimização de log e retenção conforme `P13`.
- [ ] Observabilidade emitida e painel/alerta funcionando; suporte diagnostica pelo `idCorrelacao` e runbook atualizado.
- [ ] Feature flag/piloto, critério de pausa/reversão e comunicação a suporte/cooperativas prontos quando a entrega for gradual.
- [ ] Documentação de handoff atualizada e alinhada ao comportamento entregue, sem divergência entre contrato, canal e suporte.

**DoR × DoD, sem misturar:** DoR é o filtro de entrada (dá para começar sem inventar regra no meio da sprint); DoD é o filtro de saída (dá para chamar de entregue com evidência). Épico também tem DoR e DoD próprios, escritos em cada épico; a DoD da US não substitui a do épico.

## Parâmetros, valores propostos e TBDs com dono

Número sem dono vira promessa inventada. Por isso cada parâmetro usado nos critérios tem ID (`Pnn`), estado e dono: **proposto** é valor de partida para refinamento e teste, não SLA vigente; **TBD bloqueante** precisa fechar na DoR da US que o usa.

| ID | Parâmetro | Valor proposto / estado | Dono da decisão | Usado em |
| --- | --- | --- | --- | --- |
| `P01` | Visibilidade da solicitação aceita | **proposto** resposta do aceite já traz `idSolicitacao`, estado e previsão; consulta seguinte mostra o pendente com p95 ≤ 5 s após o aceite | Core + canais | US1, US2, US7 |
| `P02` | Cache: TTL e invalidação | **proposto** posição/histórico TTL 60 s; catálogo TTL 300 s; estado de solicitação sem cache compartilhado; invalidação por evento após aplicar, resgatar, cancelar e cargar | Arquitetura + dados | US1, US3, US6, US7 |
| `P03` | Data freshness da posição final | **TBD bloqueante** horário esperado de conclusão da carga; **proposto** estado `DESATUALIZADA`, código `DATA_FRESHNESS_ESTADO` em `mensagens` quando o dado servido passar do limite, e alerta operacional a partir de horário esperado + 30 min; métrica: idade/defasagem do dado (data age/lag) | Dados + operação | US1, US3, US7 |
| `P04` | Latência (exclui liquidação) | **proposto** leitura p95 ≤ 800 ms e p99 ≤ 2 s; pré-validação p95 ≤ 1 s; aceite p95 ≤ 2 s, sob carga de pico a definir | Arquitetura + SRE | Todas |
| `P05` | Paginação e período do histórico | **proposto** `limite` padrão 50, máximo 100, cursor opaco; período máximo de 24 meses por consulta | Produto + arquitetura | US3 |
| `P06` | Idempotência | **proposto** retenção da `Idempotency-Key` por 24 h; mesma chave com payload diferente retorna 409 `CHAVE_IDEMPOTENCIA_REUTILIZADA` | Core + segurança | US2, US4, US5 |
| `P07` | Validade da prévia | **proposto** prévia vale 5 min como referência; confirmação sempre revalida saldo, janela e elegibilidade | Produto + core | US4 |
| `P08` | Corte de liquidação, cancelamento e calendário | **proposto** corte de liquidação às 17:00:00 `America/Sao_Paulo`, inclusive; cancelamento entre 00:00 e 17:59 só para solicitação ainda não liquidada (premissa detalhada na US2), com `podeCancelar` e `prazoCancelamento` na resposta; **TBD bloqueante** calendário de feriados e regra de próxima janela | Core + liquidação | US2, US4 |
| `P09` | Arredondamento e tolerância | **proposto** valores monetários com 2 casas; tolerância de conciliação de R$ 0,01 por operação; acima disso é divergência | Cálculo + financeiro | US1, US3, US4, US7 |
| `P10` | Fronteiras de IR/IOF nos exemplos | **TBD bloqueante** confirmar alíquotas e contagem de dias com tributário/cálculo; fixtures de borda em 180/181, 360/361, 720/721 dias (IR) e 29/30/31 dias (IOF), quando aplicáveis (a regra por data de emissão está em `P17`) | Tributário + cálculo | US1, US4, US6 |
| `P11` | Acessibilidade do canal | **proposto** WCAG 2.2 AA: foco visível, leitor de tela anuncia estado/erro, informação nunca só por cor, alvo de toque ≥ 44 px | Canais + UX | Todas com tela |
| `P12` | Disponibilidade e error budget | **TBD bloqueante** definir antes do piloto; degradação transparente (estado/data-base) já é obrigatória sem esperar o número | SRE + operação | US7 e leituras |
| `P13` | Retenção de linha do tempo, logs e auditoria | **TBD bloqueante** prazos e minimização validados; log sem token e sem payload financeiro completo sem necessidade | Compliance + privacidade | US2, US3, US5, US7 |
| `P14` | Rate limit | **TBD bloqueante** limites por cliente/endpoint; comportamento já definido: 429 com `Retry-After`, backoff e idempotência | Segurança + arquitetura | US5 e escritas |
| `P15` | Método e corpo de `titulos/disponiveis` | **Decidido:** `POST /api/v2/titulos/disponiveis` com corpo `{idCliente, numCooperativa, numConta}` — preserva o recurso do case e o contexto do cliente necessário à elegibilidade; decisão fechada | Arquitetura + produto | US6 |
| `P16` | Limite e elegibilidade da garantia (FGCoop) | **TBD bloqueante** fonte, limite e texto aprovados por compliance; campo é obrigatório no catálogo, valor não é inventado neste documento | Compliance + produto | US6 |
| `P17` | Regra tributária versionada por data de emissão/integralização | **TBD bloqueante só para exibir a alíquota nova como confirmada** (US1, US4 e US6 seguem sem esperar: sem regra confirmada, o líquido sai como estimativa); confirmar com tributário o critério exato de transição (emitido e integralizado, ou totalmente pago) e a regulamentação da Lei nº 15.588/2026 (sancionada sem vetos em 15/12/2026 e publicada no DOU em 16/12/2026; conforme noticiado, IR de 5% na fonte para LCI/LCA de pessoa física emitidos e integralizados a partir de 01/01/2027, com estoque até 31/12/2026 preservado). **Proposto:** o lote e o título do catálogo carregam `regraTributariaId`; o cálculo usa a regra da data de emissão/integralização do lote e nunca recalcula lote antigo com regra nova | Tributário + cálculo + compliance | US1, US4, US6 |

## Mapa de épicos, histórias e dependências

**Mapa — 3 épicos, 7 US e dependências entre histórias**

```mermaid
flowchart LR
    subgraph E1["E1 · Acompanhar o investimento"]
        US1["US1 · Posição completa"]
        US2["US2 · Estado e linha do tempo"]
        US3["US3 · Histórico consolidado"]
    end
    subgraph E2["E2 · Movimentar com regra clara"]
        US4["US4 · Prévia antes de confirmar"]
        US5["US5 · Bloqueio e erro explicados"]
    end
    subgraph E3["E3 · Decidir e confiar no dado"]
        US6["US6 · Comparar RDC, LCI e LCA"]
        US7["US7 · Data freshness, conciliação e rastreabilidade"]
    end
    R["Confiança pós-aplicação"]
    E1 --> R
    E2 --> R
    E3 --> R
    US7 -. "sustenta o dado de" .-> US1
    US7 -. "sustenta o dado de" .-> US3
    US2 -. "estado alimenta" .-> US1
    US2 -. "eventos alimentam" .-> US3
    TAX["Taxonomia de erros (Onda 0)"] -. "usada por" .-> US4
    TAX -. "usada por" .-> US5
    REGRA["Regra do título (T06 / catálogo essencial)"] -. "alimenta" .-> US4
    REGRA -. "alimenta" .-> US6
```

Leitura: E1 mostra e acompanha, E2 movimenta sem tentativa e erro, E3 sustenta decisão e confiança no dado. Setas tracejadas são dependências de sustentação: US7 sustenta o dado de US1/US3, US2 alimenta posição e histórico, a taxonomia de erros é definida na Onda 0 e usada pela prévia da US4 e pelo erro explicado da US5, e a regra do título vem de `T06`/catálogo essencial, alimentando a US4 e a comparação da US6 — nenhuma história depende de outra de onda posterior.

São **3 épicos e 7 histórias**. Fora destes épicos: Tesouro Direto, LF, novos fundos, recomendação personalizada, simulador completo, resgate automático e mudança de regra de carência ou liquidação.

## Origem dos dados por US e faseamento

Nem toda US custa o mesmo tipo de trabalho. A [matriz de origem dos dados](../api/documentacao-tecnica-api.md#9-origem-dos-dados-e-faseamento), na documentação técnica, classifica cada campo do contrato em **EXISTE** (`POSICAO`/`MOVIMENTO` ou API do case), **DERIVADO** (regra/cálculo), **FONTE EXTERNA** (catálogo, conta corrente, compliance) e **PERSISTÊNCIA NOVA** (solicitação, eventos, idempotência, conciliação). Resumo por US:

| US | Origem predominante | Dependência nova que manda no esforço |
|---|---|---|
| US1 · Posição completa | EXISTE + DERIVADO | Pendente separado depende do registro de solicitação (US2); consolidado e elegibilidade são regra com dono |
| US2 · Estado e linha do tempo | PERSISTÊNCIA NOVA | Eventos do core/liquidação; sem eles, vale o Plano B abaixo |
| US3 · Histórico consolidado | EXISTE | Identidade estável da movimentação, vínculo com a solicitação e conciliação |
| US4 · Prévia antes de confirmar | FONTE EXTERNA + DERIVADO | Saldo/limites da conta, regra do título e recálculo com revalidação |
| US5 · Bloqueio e falha explicados | DERIVADO | Inventário de motivos reais do core e correlação auditável |
| US6 · Comparar RDC, LCI e LCA | FONTE EXTERNA | Catálogo governado (carência, liquidez, tributação, custo, risco, garantia) com dono e vigência |
| US7 · Data freshness e conciliação | PERSISTÊNCIA NOVA + DERIVADO | Conciliação/divergência e alertas; idade do dado é derivada da data-base |

Faseamento, coerente com as ondas do trade-off: exposição do existente primeiro (US1 sem pendente, US3 sobre `MOVIMENTO`, erro semântico na borda), com data-base visível mesmo se ainda D1; a frente nova pesada — solicitação/estado/eventos, idempotência e conciliação — entra na Onda 1 em paralelo, porque é ela que acaba com a invisibilidade; prévia completa, cache condicionado e comparação com catálogo governado vêm nas Ondas 2–3, sobre a base.

**Plano B de US2:** se, na DoR da Onda 1, o core/liquidação não confirmar eventos de aceite, liquidação, rejeição e falha com dono e prazo, a solicitação é registrada na borda da API com estado mínimo — aceita com previsão e desfecho fechado por conciliação com `MOVIMENTO`/`POSICAO` — e os estados intermediários finos e a linha do tempo completa ficam para o segundo momento. Sem movimento correspondente depois da janela, a solicitação segue em `FALHOU`, sem estado novo, com o código `MOVIMENTO_NAO_CONFIRMADO` (proposto) e alerta operacional. `FALHOU` com `MOVIMENTO_NAO_CONFIRMADO` não é retentável: aguarda conciliação (`podeTentarNovamente: false`), para não duplicar uma aplicação que pode ter liquidado. Nesse cenário, `podeCancelar` significa “dentro da janela e sem evidência de liquidação”, e o cancelamento é confirmado pelo desfecho, sem promessa de garantia até as 17:59. Os critérios de aceite não mudam de intenção; muda a granularidade de estado que pode ser prometida no trimestre, registrada na DoR da US2.

## Arquitetura e service blueprint resumidos

**Service blueprint e arquitetura conceitual**

```mermaid
flowchart TB
    subgraph COOP["Cooperado"]
        C1["Entender e comparar"]
        C2["Aplicar ou resgatar"]
        C3["Acompanhar e conferir"]
    end
    subgraph CANAL["Canal digital · internet banking e mobile"]
        F1["Produto, carência, liquidez, custo e garantia"]
        F2["Prévia, estado, previsão e erro acionável"]
        F3["Posição, histórico e data-base"]
    end
    subgraph API["APIs /api/v2 e modelo canônico"]
        A1["Catálogo e regras de elegibilidade"]
        A2["Estado da operação e linha do tempo"]
        A3["Posição por lote e histórico consolidado"]
        A4["Erro semântico, idempotência e correlação"]
        A5["Cache com data freshness e observabilidade"]
    end
    subgraph CORE["Core, liquidação e dados"]
        B1["Core e regras por produto e cooperativa"]
        B2["Liquidação até as 17h e janela de cancelamento"]
        B3["POSICAO e MOVIMENTO"]
        B4["Carga D1 evoluindo para D0 ou incremental"]
        B5["Conciliação e qualidade do dado"]
    end
    subgraph SUP["Cooperativa, suporte e governança"]
        S1["Mesma linha do tempo do cooperado"]
        S2["Runbook por ID de correlação"]
        S3["Conduta, auditoria e guardrails"]
    end
    C1 --> F1 --> A1 --> B1
    C2 --> F2 --> A2 --> B1
    A2 --> B2
    C3 --> F3 --> A3
    B3 --> A3
    B4 --> A3
    B5 --> A3
    A4 -.-> A2
    A5 -.-> A3
    A2 --> S1
    A4 --> S2
    S3 -. "guardrail" .-> API
```

Leitura: a dor aparece na tela, mas nasce na combinação de dado, regra, estado, contrato de API e operação. O canal só é claro se o back-end entregar produto, posição, estado, regra e histórico com a mesma verdade operacional — uma verdade para cooperado, canal, suporte e cooperativa.

| Camada | Responsabilidade no handoff |
| --- | --- |
| Cooperado | Entender, aplicar, acompanhar, resgatar e conferir sem ajuda; expectativa de confirmação e de acesso ao dinheiro |
| Canal digital | Exibir estado, líquido, datas, elegibilidade e erro na linguagem combinada; contrato de experiência com o back-end |
| APIs /api/v2 e modelo canônico | Estado da operação, posição por lote, histórico, regras, cálculo, erro semântico, idempotência, cache com data freshness e observabilidade |
| Core, liquidação e dados | Regras por produto/cooperativa, liquidação até as 17h, janela de cancelamento, `POSICAO`/`MOVIMENTO`, carga D1 → D0/incremental e conciliação |
| Suporte e governança | Mesma linha do tempo do cooperado, runbook por correlação, conduta, auditoria e guardrails |

## Máquinas de estado

Estados e transições permitidas/proibidas são contrato: canal, API, core, suporte e testes usam os mesmos nomes. Transição fora da máquina é defeito, não variação de implementação.

### Aplicação

**Máquina de estados da aplicação**

```mermaid
stateDiagram-v2
    [*] --> SOLICITADA: cooperado confirma aplicação
    SOLICITADA --> EM_VALIDACAO: validar saldo, mínimo, produto e janela
    EM_VALIDACAO --> REJEITADA: regra impede
    EM_VALIDACAO --> FALHOU: falha técnica ou operacional
    EM_VALIDACAO --> ACEITA_PENDENTE_LIQUIDACAO: pedido aceito
    ACEITA_PENDENTE_LIQUIDACAO --> CANCELADA: cancelamento registrado antes da liquidação
    ACEITA_PENDENTE_LIQUIDACAO --> LIQUIDADA_PENDENTE_POSICAO: liquidação até as 17h ou próxima janela
    ACEITA_PENDENTE_LIQUIDACAO --> FALHOU: falha na liquidação
    LIQUIDADA_PENDENTE_POSICAO --> ATIVA: posição atualizada e conciliada
    LIQUIDADA_PENDENTE_POSICAO --> FALHOU: divergência ou falha de carga (aguarda conciliação, sem retry)
    FALHOU --> EM_VALIDACAO: nova tentativa segura e idempotente, só pré-liquidação e com podeTentarNovamente=true
    ATIVA --> [*]
    REJEITADA --> [*]
    CANCELADA --> [*]
```

Leitura: o intervalo hoje opaco — entre aceitar, liquidar e atualizar a posição — vira estados nomeados. O cooperado não espera a posição final para saber que a operação existe. **Retry só antes da liquidação:** `FALHOU → EM_VALIDACAO` vale apenas para falha pré-liquidação com `podeTentarNovamente=true`; depois de liquidada, divergência ou falha de carga aguarda conciliação, sem nova tentativa — retentar poderia duplicar uma aplicação que já liquidou (mesma regra do Plano B).

**Premissa de cancelamento (17h × 17:59):** o case informa liquidação até as 17h e cancelamento entre 00:00 e 17:59, sem dizer se o cancelamento vale para aplicação, resgate ou ambos. Premissa adotada, igual para aplicação e resgate: o cancelamento só desfaz solicitação **ainda não liquidada**, dentro da janela diária. Exemplo: aplicou 16h50 e cancelou 17h30 — se a liquidação ainda não ocorreu, cancela e o valor volta à conta; se liquidou às 17h, o cancelamento é recusado com motivo (`409 SOLICITACAO_JA_LIQUIDADA`, com o estado final em `resultado`) e o caminho passa a ser resgate conforme carência e elegibilidade. A resposta expõe `podeCancelar` (booleano, já considerando estado e liquidação) e `prazoCancelamento` (limite da janela); depois de liquidado, `podeCancelar` é `false` mesmo antes das 17:59. Na corrida cancelamento × liquidação, vence a transição registrada primeiro de forma atômica; a outra recebe estado e motivo coerentes, e ambos os eventos ficam na linha do tempo.

| Estado | Significado | O que o cooperado vê |
| --- | --- | --- |
| `SOLICITADA` | Pedido recebido pelo canal | Valor, produto, data/hora e previsão |
| `EM_VALIDACAO` | Regras e saldo sendo verificados | Que ainda não é confirmação final |
| `ACEITA_PENDENTE_LIQUIDACAO` | Aceito, aguardando liquidação | Previsão de liquidação e possibilidade de cancelamento |
| `LIQUIDADA_PENDENTE_POSICAO` | Liquidou, posição ainda não atualizou | Que o investimento existe e a posição está sendo atualizada |
| `ATIVA` | Posição visível e conciliada | Bruto, líquido, datas e elegibilidade |
| `REJEITADA` | Regra impediu a operação | Motivo semântico e próximo passo |
| `FALHOU` | Falha técnica ou operacional | Se pode tentar novamente e ID de suporte |
| `CANCELADA` | Cancelamento registrado antes da liquidação | Data/hora e efeito no saldo |

### Resgate e cancelamento

**Máquina de estados do resgate e do cancelamento**

```mermaid
stateDiagram-v2
    [*] --> ATIVA: investimento ativo
    ATIVA --> SOLICITADA: cooperado confirma resgate elegível
    SOLICITADA --> EM_VALIDACAO: validar elegibilidade, saldo e janela
    EM_VALIDACAO --> REJEITADA: regra impede
    EM_VALIDACAO --> FALHOU: falha técnica ou operacional
    EM_VALIDACAO --> ACEITA_PENDENTE_LIQUIDACAO: pedido aceito
    ACEITA_PENDENTE_LIQUIDACAO --> CANCELADA: cancelamento registrado antes da liquidação
    ACEITA_PENDENTE_LIQUIDACAO --> LIQUIDADA: liquidação até as 17h ou próxima janela
    ACEITA_PENDENTE_LIQUIDACAO --> FALHOU: falha na liquidação
    FALHOU --> EM_VALIDACAO: nova tentativa segura e idempotente, só pré-liquidação e com podeTentarNovamente=true
    LIQUIDADA --> [*]
    REJEITADA --> [*]
    CANCELADA --> [*]
```

Leitura: separa pode resgatar e está pendente de liquidação de tentou e falhou — situações que hoje podem parecer o mesmo bloqueio; a terceira, não pode resgatar ainda, é a prévia com `elegivel: false`. Os nomes são os do contrato da API (enum `estado` da solicitação). **Elegibilidade não é estado:** carência ou regra que impede o resgate aparece na prévia (`elegivel: false`, com motivo e data de liberação) e a tentativa de resgate recebe `409 PRODUTO_EM_CARENCIA`, sem criar solicitação. Cancelamento também não tem estado intermediário: quem grava primeiro, liquidação ou cancelamento, vence; se já liquidou, o cancelamento é recusado com motivo e a solicitação segue `LIQUIDADA`. Cancelamento fora da janela — ou depois da liquidação, mesmo antes das 17:59 — é recusado com motivo e a solicitação segue no estado vigente, pela mesma premissa da máquina de aplicação: só cancela o que ainda não liquidou, com `podeCancelar` e `prazoCancelamento` explícitos.

| Estado | Significado | O que o cooperado vê |
| --- | --- | --- |
| `SOLICITADA` | Pedido recebido | Bruto, impostos estimados e líquido estimado |
| `EM_VALIDACAO` | Elegibilidade e saldo sendo verificados | Que ainda não é conclusão |
| `ACEITA_PENDENTE_LIQUIDACAO` | Aceito, aguardando liquidação | Previsão de crédito/disponibilidade |
| `LIQUIDADA` | Valor liquidado conforme regra | Valor efetivado e data/hora |
| `REJEITADA` / `FALHOU` / `CANCELADA` | Regra impediu, falhou ou cancelou | Motivo e próximo passo, retry seguro ou efeito na posição |

### Posição, data freshness e conciliação

**Máquina de estados da posição, de data freshness e da conciliação** (máquina distinta das da aplicação e do resgate: o objeto aqui é a posição exibida, não a solicitação)

```mermaid
stateDiagram-v2
    [*] --> SEM_POSICAO_FINAL: nenhuma operação liquidada
    SEM_POSICAO_FINAL --> ACEITA_PENDENTE_LIQUIDACAO: aplicação aceita
    ACEITA_PENDENTE_LIQUIDACAO --> LIQUIDADA_PENDENTE_POSICAO: liquidou, posição ainda não atualizou
    LIQUIDADA_PENDENTE_POSICAO --> EM_CONCILIACAO: carga D0 ou D1 recebida
    EM_CONCILIACAO --> ATUALIZADA: posição, movimento e estado conferem
    EM_CONCILIACAO --> DIVERGENTE: diferença sem explicação
    DIVERGENTE --> EM_CONCILIACAO: correção ou reprocessamento
    ATUALIZADA --> DESATUALIZADA: idade do dado acima do limite P03
    DESATUALIZADA --> EM_CONCILIACAO: nova carga ou invalidação de cache
    ATUALIZADA --> ACEITA_PENDENTE_LIQUIDACAO: nova aplicação ou resgate aceito
    ATUALIZADA --> INDISPONIVEL: origem ou cache sem dado servível
    INDISPONIVEL --> EM_CONCILIACAO: origem restabelecida
    ACEITA_PENDENTE_LIQUIDACAO --> ATUALIZADA: cancelamento concluído sem efeito na posição
```

Leitura: a posição exibida também tem estado. Esta máquina é de outro objeto: os nomes que coincidem com o contrato (`ACEITA_PENDENTE_LIQUIDACAO`, `LIQUIDADA_PENDENTE_POSICAO`) são os mesmos da solicitação; os demais (`SEM_POSICAO_FINAL`, `EM_CONCILIACAO`, `ATUALIZADA`, `DESATUALIZADA`, `DIVERGENTE`, `INDISPONIVEL`) descrevem a conciliação e a data freshness da posição (US1 e US7), e o contrato expõe os dois eixos: `estadoPosicao` com os estados desta máquina e `situacaoDataFreshness` (`ATUALIZADO`, `DEFASADO`, `DESCONHECIDO`) para a idade do dado — `DESATUALIZADA` corresponde a `DEFASADO`; os demais estados de conciliação não se resumem à idade. Pendente de liquidação, liquidada aguardando carga, desatualizada, divergente e indisponível são situações distintas, cada uma com comportamento de exibição próprio — nenhuma finge ser posição atualizada.

| Estado da posição | Significado | Comportamento de exibição |
| --- | --- | --- |
| `SEM_POSICAO_FINAL` | Nenhuma operação liquidada ainda | Consolidado final vazio explicado; pendente visível se houver |
| `ACEITA_PENDENTE_LIQUIDACAO` | Solicitação aceita não liquidada | Pendente separado do saldo final, com previsão |
| `LIQUIDADA_PENDENTE_POSICAO` | Liquidou, carga ainda não refletiu | Investimento existe; posição sendo atualizada |
| `EM_CONCILIACAO` | Carga recebida, conferindo posição × movimento × conta | Manter último estado válido com data-base até concluir |
| `ATUALIZADA` | Conciliada e dentro do limite de idade | Bruto, líquido, datas, elegibilidade e data-base |
| `DESATUALIZADA` | Idade do dado acima do limite `P03` | Data-base e idade visíveis; buscar dado atualizado |
| `DIVERGENTE` | Diferença sem explicação na conciliação | Não exibir como certo; alerta e trilha da US7 |
| `INDISPONIVEL` | Origem/cache sem dado servível | Indisponibilidade explícita, nunca zero como verdade |

**Regras de comunicação de estado:** nunca mostrar pendente como posição final; nunca esconder operação aceita porque a carga não chegou; previsão é previsão, não garantia; fim de semana, feriado e janela em linguagem simples; linha do tempo acessível no histórico; suporte localiza por ID de correlação.

## Sequência ponta a ponta e linha do tempo de visibilidade

**Sequência — canal, API, core, liquidação, posição e suporte**

Os diagramas de sequência com endpoints, cabeçalhos, estados e códigos estão em [documentos-backend.md, seção 3](documentos-backend.md#3-diagramas-de-sequência-do-case): consulta ([3.1 Consultar posição e histórico](documentos-backend.md#31-consultar-posição-e-histórico)), aplicação ([3.2 Aplicar, caminho feliz](documentos-backend.md#32-aplicar-caminho-feliz)), resgate ([3.3 Resgatar, com elegibilidade e carência](documentos-backend.md#33-resgatar-com-elegibilidade-e-carência)), cancelamento ([3.4 Cancelar e a corrida com a liquidação](documentos-backend.md#34-cancelar-e-a-corrida-com-a-liquidação)), falha e nova tentativa ([3.5 Falha e nova tentativa segura](documentos-backend.md#35-falha-e-nova-tentativa-segura)), Plano B ([3.6 Plano B: o core não envia eventos](documentos-backend.md#36-plano-b-o-core-não-envia-eventos)), liquidação e conciliação ([3.7 Liquidação e conciliação](documentos-backend.md#37-liquidação-e-conciliação)) suporte ([3.8 Suporte e cooperativa leem a mesma linha do tempo](documentos-backend.md#38-suporte-e-cooperativa-leem-a-mesma-linha-do-tempo)) e comparação de títulos ([3.9 Comparar títulos](documentos-backend.md#39-comparar-títulos)). Cada história tem um subitem **Sequência** que aponta para os passos que ela cobre.

Leitura: solicitação repetida não duplica operação; pendente não vira saldo final; posição sempre tem data-base; divergência gera estado visível e trilha; cache não esconde operação recém-aceita nem serve dado sem data freshness conhecida.

**Linha do tempo — solicitação, liquidação e visibilidade**

```mermaid
flowchart LR
    T0["T0 · Solicitação<br/>cooperado confirma"] --> T1["Aceite imediato<br/>visível como pendente"]
    T1 --> T2["Janela de liquidação<br/>até as 17h ou próxima janela"]
    T2 --> T3["Liquidado<br/>ainda pendente de posição"]
    T3 --> T4["Carga D0 ou D1<br/>posição atualizada"]
    T4 --> T5["Conciliado<br/>bruto, líquido, datas e histórico"]
    T1 -. "fim de semana ou feriado" .-> W["Previsão da próxima janela<br/>sem invisibilidade"]
    W --> T2
    T1 -. "cancelamento na janela" .-> X["Cancelado<br/>efeito visível"]
    T2 -. "falha ou divergência" .-> Y["Falhou ou divergente<br/>motivo e correlação"]
```

Leitura: visibilidade não espera a posição final. Assim que a operação é aceita, aparece como pendente com previsão; a posição final entra depois, conciliada e com data-base. Fim de semana, cancelamento e falha são desvios nomeados, não invisibilidade.

## E1 — Acompanhar o investimento

**Resultado:** O cooperado enxerga o que tem, em que estado está e o que aconteceu.

### Objetivo

Entregar a representação confiável do investimento depois da aplicação: posição completa por lote e consolidada (US1), estado acompanhável de cada solicitação (US2) e histórico consolidado conciliado (US3). É o épico que responde “meu dinheiro foi investido, quanto tenho líquido, quando posso resgatar e o que aconteceu?”.

### Problema e evidência

- O grupo de causas de informação de produto, dado existente não exposto e data freshness/estado reúne 13 de 26 feedbacks (10/26 sem os três itens mais contestáveis; conclusão corroborada tecnicamente); “acompanhar” é a etapa mais recorrente, com 9 de 26.
- Uma cooperativa relatou reclamação no Banco Central porque o cooperado não visualizou o investimento no dia da aplicação.
- A tabela `POSICAO` já contém vencimento completo, fim de carência, juros, IR, IOF e líquido, mas as APIs expõem principalmente valor bruto e poucos atributos; a carga de saldo é D1 e a liquidação ocorre até as 17h.

### Escopo

- Posição consolidada e por operação/lote com bruto, líquido estimado, impostos, datas, elegibilidade e data-base.
- Estado e linha do tempo de aplicação, resgate e cancelamento desde o aceite, antes da posição final.
- Histórico consolidado por conta com filtros, paginação, status, bruto, impostos e líquido.

### Não escopo

- Mudar regra de carência, liquidez ou liquidação; prometer tempo real para todos os dados.
- Simulador completo, recomendação personalizada, Tesouro Direto, LF e novos fundos.
- Redesenho integral do aplicativo — o épico entrega contrato e comportamento, o canal exibe na linguagem combinada.

### Histórias deste épico

- [US1 · Posição completa](#us1--posição-completa-consolidada-e-por-operação-e1)
- [US2 · Estado e linha do tempo](#us2--estado-e-linha-do-tempo-da-solicitação-e1)
- [US3 · Histórico consolidado](#us3--histórico-consolidado-de-movimentações-e1)

### Dependências

- Core/liquidação expor estado e eventos de solicitação, liquidação, rejeição, cancelamento e falha.
- Qualidade e cálculo de `POSICAO`/`MOVIMENTO` validados, com data-base confiável e dono do cálculo definido.
- US7 (data freshness e conciliação) como sustentação do dado; contrato de experiência com internet banking e mobile.

### Métricas e guardrails

| Camada | Métricas | Leitura / sinal |
| --- | --- | --- |
| Guardrail | Divergência financeira, duplicidade pendente × posição final, reclamação grave, pendente lido como liquidado | Qualquer divergência relevante sem explicação pausa a expansão |
| Jornada | Tempo até visibilidade acompanhável; tempo até posição final; idade do dado; sucesso em achar líquido, vencimento e carência; contato por invisibilidade | Melhora frente à linha de base do piloto |
| Resultado | NPS de renda fixa, uso digital bem-sucedido, reaplicação | Leitura posterior, sem atribuir campanha ou taxa à solução |

### Definition of Ready (DoR) do épico

O épico está ready para refinamento quando: core/liquidação expondo estado e eventos — ou, sem eles, decisão registrada de seguir pelo Plano B (registro na borda com estado mínimo e desfecho por conciliação) —, qualidade e dono do cálculo de `POSICAO`/`MOVIMENTO` confirmados, `P01`/`P03` fechados e contrato de exibição com os canais combinado. Sem isso, as US do épico não entram em sprint.

### Definition of Done (DoD) do épico

- [ ] Contrato e erros no Swagger/collection; estados e transições fechados com o core.
- [ ] Critérios de aceite com teste ou roteiro de homologação, incluindo fim de semana, retry e conciliação sem duplicar.
- [ ] Canal exibe estado, pendente separado do saldo final e data-base; suporte diagnostica pelo ID de correlação.
- [ ] Instrumentação de tempo entre estados, idade do dado e contato por invisibilidade emitida.

### US1 — Posição completa consolidada e por operação (E1)

> Como cooperado com investimento em renda fixa, quero ver minha posição consolidada e por operação, com valor bruto, líquido estimado, impostos, vencimento, carência e data-base, para saber quanto tenho líquido e quando posso resgatar sem depender do atendimento.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; fatiar no refinamento sem virar task. |
| Fatiamento sugerido | A) consolidado + data-base + pendente separado · B) detalhe por lote, elegibilidade e cálculo · C) estados desatualizado/indisponível e acessibilidade. |
| DoR específico (bloqueantes) | `P03` (horário esperado da carga), `P09`/`P10` (arredondamento e fronteiras de imposto) e dono do cálculo nomeado. `P17` (regra tributária por data de emissão) bloqueia apenas exibir a alíquota nova como confirmada: o núcleo não espera por ele, porque sem regra confirmada o líquido sai como estimativa. |
| Dependências | US7 (data freshness/conciliação), US2 (estado do pendente), qualidade de `POSICAO`. |

#### Contexto

Hoje a posição expõe principalmente valor bruto e o detalhe traz ano de vencimento no exemplo; líquido, impostos, datas completas, elegibilidade e data-base existem ou são deriváveis em `POSICAO`, mas não chegam ao canal. Consolidado não pode esconder lote: se uma parte pode resgatar e outra está em carência, isso precisa ficar visível.

#### Regras de negócio

- Cada aplicação é um lote/operação com regras próprias de carência, vencimento, imposto e elegibilidade; o consolidado é a soma explicável dos lotes.
- A regra tributária é do lote e vale pela data de emissão/integralização (`P17`): LCI/LCA emitidos antes e depois de uma mudança de lei convivem no mesmo consolidado, cada um com a sua regra, e nenhum lote é recalculado retroativamente. Sem regra confirmada, o líquido é rotulado como estimativa sujeita à confirmação.
- Valor financeiro sempre com moeda (`BRL`), natureza (bruto, líquido estimado ou efetivado) e data-base; líquido estimado é rotulado como estimativa, com IR/IOF e custos separados.
- Solicitação pendente aparece em `solicitacoesPendentes`, separada da posição final, e nunca soma ao saldo final nem duplica quando a posição liquidada chegar.
- Elegibilidade é por operação: `elegivelResgate` falso exige `motivoNaoElegivel` e `dataLiberacaoResgate` quando houver.
- Rentabilidade percentual tem definição explícita de período, bruto/líquido e método; taxa contratada não é rentabilidade realizada.
- Posição servida de cache traz data-base e idade do dado e nunca esconde operação recém-aceita.

#### Fluxo principal e exceções

**Fluxo US1 — consultar posição**

```mermaid
flowchart TB
    A["Cooperado abre investimentos"] --> B["Canal consulta posição consolidada"]
    B --> C{"Dado servível com data-base?"}
    C -- "Não" --> D["Mostrar indisponibilidade ou última data-base<br/>sem fingir data freshness"]
    C -- "Sim" --> E{"Existe solicitação pendente?"}
    E -- "Sim" --> F["Mostrar pendente separado do saldo final<br/>com estado e previsão"]
    E -- "Não" --> G["Mostrar consolidado"]
    F --> G
    G --> H["Detalhe por operação e lote"]
    H --> I["Bruto, juros, IR, IOF e líquido estimado"]
    H --> J["Vencimento, fim de carência e elegibilidade"]
    H --> K["Data-base e idade do dado"]
    I --> L{"Quer resgatar ou conferir histórico?"}
    J --> L
    K --> L
    L -- "Resgatar" --> M["Segue para prévia da US4"]
    L -- "Histórico" --> N["Segue para US3"]
    L -- "Não" --> O["Fim da consulta"]
```

Leitura: pendente separado do saldo final, detalhe por lote e data-base sempre visíveis; indisponibilidade não finge data freshness.

| Exceção | Comportamento esperado |
| --- | --- |
| Sem posição final, com pendente | Mostrar pendente com estado e previsão; consolidado final pode estar vazio sem parecer erro |
| Cache ou carga atrasada | Exibir última data-base e idade do dado; buscar dado atualizado quando a regra de data freshness exigir |
| Lotes com elegibilidade diferente | Consolidado não resume como “pode resgatar”; detalhe mostra quem pode e quem está em carência |
| Divergência de conciliação | Não exibir número como certo; estado divergente e trilha da US7 |

#### Sequência

A consulta da posição segue o diagrama [3.1 Consultar posição e histórico](documentos-backend.md#31-consultar-posição-e-histórico) (passos 2 a 12: leitura com cache, `ETag` e `304`, data-base, idade do dado e `situacaoDataFreshness`; passo 14: rótulo de `DEFASADO` e `DESCONHECIDO`). A publicação da posição só depois de conciliada está em [3.7 Liquidação e conciliação](documentos-backend.md#37-liquidação-e-conciliação) (passos 5 a 7).

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US1-01** **Dado** cooperado com RDC, LCI e LCA ativos, **quando** abrir investimentos, **então** vê consolidado e cada operação com aplicado, bruto, juros, IR, IOF, líquido estimado rotulado como estimativa, vencimento completo, fim de carência, elegibilidade, moeda `BRL` e `dataBase`; o consolidado é a soma explicável dos lotes ativos.
2. **CA-US1-02** **Dada** aplicação aceita e ainda não liquidada, **quando** consultar a posição, **então** ela aparece em `solicitacoesPendentes` com estado e previsão, fora do saldo final, dentro do prazo `P01`.
3. **CA-US1-03** **Dado** pendente visível e carga da posição liquidada concluída e conciliada, **quando** consultar novamente, **então** o pendente é substituído pela operação ativa uma única vez, sem duplicar valor no consolidado (tolerância `P09`).
4. **CA-US1-04** **Dada** operação em carência, **quando** consultar o detalhe, **então** `elegivelResgate=false` com `motivoNaoElegivel` semântico e `dataLiberacaoResgate`; lote elegível do mesmo consolidado continua elegível.
5. **CA-US1-05** **Dada** operação cuja carência termina na data de liberação, **quando** consultar no instante da liberação em `America/Sao_Paulo`, **então** `elegivelResgate=true` e o motivo some; um minuto antes, continua não elegível.
6. **CA-US1-06** **Dada** posição servida de cache ou carga atrasada, **quando** responder, **então** a resposta traz `dataBase`, `idadeDadoSegundos`, `situacaoDataFreshness` e `estadoPosicao`; acima do limite `P03`, `estadoPosicao` é `DESATUALIZADA` e `situacaoDataFreshness` é `DEFASADO` e o canal não apresenta o dado como atual.
7. **CA-US1-07** **Dado** cooperado sem posição final ou origem indisponível, **quando** consultar, **então** recebe estado vazio explicado (`estadoPosicao: SEM_POSICAO_FINAL`) ou `estadoPosicao: INDISPONIVEL` com data-base quando houver — nunca saldo zero fingindo ser verdade.
8. **CA-US1-08** **Dado** token de outra conta/cooperativa, **quando** consultar a posição, **então** recebe `SEM_PERMISSAO` sem nenhum campo da posição e sem confirmação de existência de operação alheia.
9. **CA-US1-09** **Dado** consolidado com lotes de LCI/LCA emitidos e integralizados sob regras tributárias diferentes (por exemplo, até 31/12/2026 e a partir de 01/01/2027) e lotes de RDC, **quando** consultar a posição, **então** cada lote usa a regra da sua data de emissão/integralização (`regraTributariaId`), o líquido do consolidado é a soma dos líquidos dos lotes, nenhum lote é recalculado com regra posterior e, sem regra confirmada (`P17`), o líquido aparece como estimativa sujeita à confirmação.

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| Carência na fronteira | Liberação em 06/01/2027; consultas em 05/01 23:59 e 06/01 00:00 (`America/Sao_Paulo`) | Antes: não elegível com motivo e data. No instante: elegível, motivo ausente. Instante exato confirmado na DoR com o core. |
| Lotes mistos | RDC elegível de R$ 1.000,00 + LCI em carência de R$ 2.000,00 | Consolidado soma os dois; elegibilidade aparece por lote, sem liberar a LCI nem travar o RDC. |
| Pendente → ativa | Aplicação aceita de R$ 500,00; depois carga conciliada | Antes: R$ 500,00 só em pendentes. Depois: R$ 500,00 só na posição ativa. Nunca R$ 1.000,00. |
| Virada de regra tributária (valores ilustrativos) | Duas LCI de R$ 1.000,00, uma emitida e integralizada em 30/12/2026 e outra em 02/01/2027, na mesma posição | Cada lote mostra a sua `regraTributariaId`; o líquido de cada um segue a regra do cadastro `P17`; o consolidado é a soma; nenhum lote é recalculado com a regra do outro. |
| Emissão e integralização em anos diferentes | LCI emitida em 2026 e integralizada em 2027, ou o contrário | Vale o critério confirmado em `P17` (emitido e integralizado, ou totalmente pago); até a confirmação, o líquido é estimativa sujeita à confirmação e não se promete isenção. |
| Fronteira de imposto | Lote RDC nos dias 180/181, 360/361, 720/721 e IOF em 29/30/31 dias, quando aplicável (`P10`) | IR/IOF e líquido estimado batem com a fixture aprovada pelo dono do cálculo, com arredondamento `P09`. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Latência `P04`; cache `P02` sem esconder pendente recém-aceito (`P01`); idade do dado sempre exposta. |
| Segurança / privacidade | Autorização por cooperado/conta/cooperativa; resposta sem dado de outra conta; log sem payload financeiro completo (`P13`). |
| Acessibilidade / canal | `P11`; bruto × líquido e elegibilidade anunciáveis por leitor de tela, sem depender só de cor. |
| Degradação | `DESATUALIZADA`/`INDISPONIVEL` explícitos com data-base; nunca zero ou lista vazia como verdade. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **GET** `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao` — posição consolidada, operações e solicitações pendentes
- **GET** `/api/v2/operacoes/{idOperacao}/detalhes` — detalhe completo do lote

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| `dataBase`, `idadeDadoSegundos` | Data/hora ISO 8601 e idade do dado servido | Carga/modelo canônico; obrigatórios |
| `resumo.valorAplicado/valorBrutoAtual/valorLiquidoEstimado` | Consolidado em `BRL` | Soma dos lotes ativos, sem pendente |
| `operacoes[].estado` | `ATIVA`, `LIQUIDADA_PENDENTE_POSICAO`, `ENCERRADA` (elegibilidade é campo à parte) | Modelo de estado da US2 |
| `valorAplicado`, `valorBrutoAtual`, `jurosAcumulados` | Principal, bruto e juros do lote | `POSICAO` com data-base |
| `irEstimado`, `iofEstimado`, `valorLiquidoEstimado` | Impostos e líquido estimado | Cálculo com dono e premissa definidos |
| `dataAplicacao`, `dataVencimento`, `dataFimCarencia` | Datas completas do lote | `POSICAO`; nunca só o ano |
| `elegivelResgate`, `motivoNaoElegivel`, `dataLiberacaoResgate` | Elegibilidade atual e liberação | Regra de produto/cooperativa |
| `operacoes[].regraTributariaId` | Regra tributária do lote | Snapshot gravado na aplicação a partir da data de emissão/integralização (`P17`); nunca re-resolvido depois |
| `solicitacoesPendentes[]` | Aplicações/resgates aceitos não liquidados | Estado da US2, fora do saldo final |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 403 `SEM_PERMISSAO` | Conta não autorizada para o token | Reautenticar ou suporte, sem vazar dado |
| 404 `RECURSO_NAO_ENCONTRADO` | Detalhe inexistente ou não revelável | Voltar à posição |
| 503 `SERVICO_INDISPONIVEL` | Origem indisponível sem dado servível | Tentar novamente; canal mostra indisponibilidade, não zero |

#### Observabilidade

Latência, erro e idade do dado por endpoint/cooperativa/produto/horário; consulta a líquido, vencimento e carência; divergência entre consolidado e soma dos lotes; cache hit com idade servida.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US1-01` | Contrato de API + E2E de canal | Resposta e tela com todos os campos; consolidado = soma dos lotes. |
| `CA-US1-02` a `CA-US1-03` | Integração de estado/conciliação | Pendente visível em `P01` e transição sem duplicar. |
| `CA-US1-04` a `CA-US1-05` | Unitário de regra/data + contrato | Véspera, instante e depois da liberação, com fuso. |
| `CA-US1-06` a `CA-US1-07` | Contrato de data freshness + E2E de degradação | Data-base/idade/estado corretos; vazio e indisponível explicados. |
| `CA-US1-08` | Segurança/autorização | Conta alheia sem vazamento nem confirmação de existência. |
| `CA-US1-09` | Regra tributária por data de emissão | Lotes sob regras distintas somam sem retroatividade; regra pendente aparece como estimativa. |
| Exemplos de borda | Unitário de cálculo com fixtures `P10` | Líquido conferido nas fronteiras de IR/IOF e lotes mistos. |

#### Definition of Done (DoD) da US1

- [ ] Critérios `CA-US1-01` a `CA-US1-09` e exemplos de borda verdes, com fixtures de cálculo aprovadas pelo dono do cálculo.
- [ ] Contrato de posição/detalhe e erros no Swagger/collection; consolidado reconciliado com a soma dos lotes em homologação.
- [ ] Canal exibe pendente separado do saldo final, líquido como estimativa e data-base, com acessibilidade `P11` verificada.
- [ ] Métricas de latência, idade do dado e divergência consolidado × lotes emitidas e com alerta conforme `P03`.
- [ ] Suporte responde “quanto tenho e quando posso resgatar” pela mesma posição, sem planilha paralela.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Líquido estimado lido como garantido — mitigar com rótulo, impostos/custos e data-base.
- Cálculo de IR/IOF ou rentabilidade incorreto — dono do cálculo, exemplos conferíveis e conciliação.
- Mais campos piorarem performance em pico — modelo de leitura, paginação onde couber e teste de carga.

### US2 — Estado e linha do tempo da solicitação (E1)

> Como cooperado que solicitou aplicação, resgate ou cancelamento, quero acompanhar cada solicitação por estado e linha do tempo até a liquidação ou a conclusão, para ter certeza do que aconteceu com o meu dinheiro mesmo antes de a posição final atualizar.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; é a US da dor mais grave (invisibilidade pós-aplicação). |
| Fatiamento sugerido | A) aplicação aceita + linha do tempo · B) resgate e cancelamento acompanháveis · C) concorrência, idempotência e falha/retry. |
| DoR específico (bloqueantes) | `P01`, `P06`, `P08` (corte e calendário de feriados) e regra determinística de cancelamento × liquidação fechada com o core. |
| Dependências | Core/liquidação expondo eventos (ou Plano B na borda); taxonomia de erros da Onda 0; posição da US1 para a transição sem duplicar. |

#### Contexto

É a história da dor mais grave da amostra: aplicação invisível entre a solicitação e a carga da posição, inclusive com reclamação no Banco Central relatada por uma cooperativa. O mesmo desenho vale para resgate e cancelamento: nenhuma movimentação fica invisível entre solicitação e liquidação.

#### Regras de negócio

- Solicitação aceita é visível como pendente de liquidação dentro de `P01` — inclusive em fim de semana e feriado — sem esperar a carga seguinte; previsão é previsão, não garantia.
- Pendente não é saldo final: aparece identificado separadamente e não duplica quando a posição liquidada chegar.
- Cada transição gera evento imutável na linha do tempo com data/hora, estado anterior e novo, previsão e correlação.
- Transição de estado é atômica ou protegida por versão; cancelamento e liquidação concorrentes têm regra determinística: vence a transição registrada primeiro. Premissa 17h × 17:59: cancelamento (00:00–17:59) só desfaz solicitação ainda não liquidada, para aplicação e resgate; liquidou, o cancelamento é recusado e o caminho é a movimentação inversa conforme elegibilidade. `podeCancelar` já reflete estado e liquidação; `prazoCancelamento` informa o limite da janela.
- Retry com a mesma `Idempotency-Key` devolve a mesma solicitação; mesma chave com payload diferente retorna conflito.
- Rejeição e falha trazem código semântico, motivo simples, próximo passo e ID de correlação; `ERRO_GENERICO` só como último recurso, com alerta operacional.

#### Fluxo principal e exceções

**Fluxo US2 — acompanhar solicitação até liquidar**

```mermaid
flowchart TB
    A["Cooperado confirma aplicação, resgate ou cancelamento"] --> B["Solicitação idempotente criada"]
    B --> C{"Back-end aceitou?"}
    C -- "Rejeitou" --> D["Estado REJEITADA<br/>motivo, próximo passo e correlação"]
    C -- "Falhou" --> E{"Retry seguro com a mesma chave?"}
    E -- "Sim" --> B
    E -- "Não" --> D
    C -- "Aceitou" --> F["Visível em P01 como pendente de liquidação<br/>produto, valor, data e hora e previsão"]
    F --> G{"Cancelamento na janela?"}
    G -- "Sim" --> H["Estado CANCELADA<br/>efeito no saldo e na posição"]
    G -- "Não" --> I["Liquidação até as 17h ou próxima janela"]
    I --> J{"Liquidou e conciliou?"}
    J -- "Não" --> K["Estado FALHOU ou divergência visível<br/>suporte com a mesma linha do tempo"]
    J -- "Sim" --> L["Posição ativa ou valor efetivado<br/>evento final na linha do tempo"]
    D --> M["Linha do tempo consultável"]
    H --> M
    K --> M
    L --> M
```

Leitura: o aceite já torna a operação visível; rejeição, cancelamento e falha também são estados acompanháveis, não becos sem saída.

| Exceção | Comportamento esperado |
| --- | --- |
| Fora da janela, fim de semana ou feriado | Estado pendente com próxima janela e previsão em linguagem simples |
| Timeout do canal | Retry idempotente ou consulta do estado; nunca segunda aplicação ou segundo débito |
| Cancelamento fora da janela | Manter estado, informar motivo e previsão, sem promessa fora da regra |
| Liquidação ok, carga falhou | `LIQUIDADA_PENDENTE_POSICAO` visível; divergência escala pela US7 |

#### Sequência

O registro e o aceite da solicitação estão em [3.2 Aplicar, caminho feliz](documentos-backend.md#32-aplicar-caminho-feliz) (passos 8 a 13: chave de idempotência e estados `SOLICITADA`, `EM_VALIDACAO` e `ACEITA_PENDENTE_LIQUIDACAO`). A corrida entre cancelar e liquidar está em [3.4 Cancelar e a corrida com a liquidação](documentos-backend.md#34-cancelar-e-a-corrida-com-a-liquidação), a liquidação até a posição ativa em [3.7 Liquidação e conciliação](documentos-backend.md#37-liquidação-e-conciliação) e o desfecho sem eventos do core em [3.6 Plano B: o core não envia eventos](documentos-backend.md#36-plano-b-o-core-não-envia-eventos). A leitura da linha do tempo pelo suporte está em [3.8 Suporte e cooperativa leem a mesma linha do tempo](documentos-backend.md#38-suporte-e-cooperativa-leem-a-mesma-linha-do-tempo).

A corrida entre cancelar e liquidar, para quem lê só esta história (cópia do diagrama [3.4 Cancelar e a corrida com a liquidação](documentos-backend.md#34-cancelar-e-a-corrida-com-a-liquidação), que é a fonte única; ao mudar um, mude o outro):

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

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US2-01** **Dada** aplicação confirmada e aceita, **quando** a resposta retornar, **então** ela já traz `idSolicitacao`, estado pendente de liquidação, produto, valor, data/hora e previsão; a consulta seguinte mostra o pendente dentro de `P01`.
2. **CA-US2-02** **Dada** solicitação aceita em fim de semana ou feriado, **quando** consultar, **então** o pendente está visível com previsão da próxima janela de liquidação conforme calendário `P08`, sem esperar a carga seguinte.
3. **CA-US2-03** **Dado** pendente visível, **quando** a posição liquidada chegar e conciliar, **então** o pendente sai e a operação ativa entra uma única vez, sem duplicar no consolidado nem no histórico.
4. **CA-US2-04** **Dada** solicitação com transições, **quando** abrir a linha do tempo, **então** cada evento traz estado anterior, estado novo, data/hora com fuso, previsão vigente e `idCorrelacao`, em ordem cronológica e sem edição retroativa.
5. **CA-US2-05** **Dada** mesma `Idempotency-Key` e mesmo payload em retry ou duplo clique, **quando** repetir a solicitação, **então** recebe a mesma solicitação sem nova movimentação; mesma chave com payload diferente retorna 409 `CHAVE_IDEMPOTENCIA_REUTILIZADA` (`P06`).
6. **CA-US2-06** **Dado** cancelamento pedido dentro da janela e antes da liquidação, **quando** concluir, **então** o estado muda para cancelado com efeito no saldo explicado; fora da janela ou depois de liquidado — por exemplo, aplicação das 16h50 liquidada às 17h e cancelamento às 17h30 — retorna motivo semântico, mantém o estado vigente, informa a previsão e o próximo passo (resgate conforme elegibilidade), com `podeCancelar=false` e `prazoCancelamento` coerentes.
7. **CA-US2-07** **Dada** solicitação rejeitada ou falhou, **quando** consultar, **então** vê código semântico, motivo simples, próximo passo, `podeTentarNovamente` e `idCorrelacao` — nunca desaparece nem vira pendente eterno.
8. **CA-US2-08** **Dado** cancelamento e liquidação concorrentes, **quando** disputarem a mesma solicitação, **então** exatamente um resultado vence pela regra determinística da DoR, o outro recebe estado/motivo coerente e ambos os eventos ficam na linha do tempo.
9. **CA-US2-09** **Dado** token sem escopo ou de outra conta/cooperativa, **quando** consultar solicitação ou linha do tempo, **então** não enxerga nem confirma existência; posição de cache nunca esconde solicitação recém-aceita.

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| Corte de liquidação | Aceites às 16:59:59, 17:00:00 e 17:00:01 (`America/Sao_Paulo`, `P08`) | Previsão segue a regra de corte confirmada com o core; os três casos têm previsão testada, sem ambiguidade de “até as 17h”. |
| Fim de semana | Aplicação aceita sábado 10:00 | Pendente visível no sábado com previsão da próxima janela; não espera segunda-feira para existir. |
| Duplo clique / timeout | Dois POST idênticos com a mesma chave; um timeout após o aceite | Uma única solicitação e uma única movimentação; retry devolve a mesma solicitação. |
| Cancelamento na fronteira | Aplicação 16h50, cancelamento 17h30 com e sem liquidação às 17h; cancelamento às 17:59 e às 18:00 | Sem liquidação: cancela, valor volta à conta. Liquidada: recusa com motivo, `podeCancelar=false`, caminho é resgate conforme elegibilidade. Após 17:59: motivo + previsão, estado permanece pendente. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Aceite `P04`; visibilidade `P01`; estado de solicitação sem cache compartilhado (`P02`). |
| Segurança / privacidade | Escopos `investimentos_aplicacao`/`investimentos_resgate`/`investimentos_consulta`; cancelamento exige escopo de escrita da operação (aplicação ou resgate), nunca só consulta; identidade do cooperado validada contra o contexto autenticado, divergência retorna 403 `SEM_PERMISSAO` sem vazar dado; retenção `P13`. |
| Acessibilidade / canal | `P11`; estado e previsão anunciáveis; pendente nunca comunicado só por cor ou ícone. |
| Degradação | Falha de liquidação/carga vira estado nomeado com próximo passo; nenhum estado final é presumido sem evento. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **POST** `/api/v2/titulos/aplicar` — cria solicitação de aplicação, com `Idempotency-Key`; `202` se aceita e não liquidada
- **POST** `/api/v2/titulos/resgatar` — cria solicitação de resgate, com `Idempotency-Key`
- **POST** `/api/v2/solicitacoes/{idSolicitacao}/cancelamento` — solicita cancelamento de solicitação ainda não liquidada, com escopo de escrita conforme o tipo da solicitação
- **GET** `/api/v2/solicitacoes/{idSolicitacao}` — estado atual da solicitação
- **GET** `/api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` — eventos e estados da solicitação (o `idOperacao` aparece quando já existir)
- **GET** `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao` — posição com pendente identificado como pendente

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| `idSolicitacao`, `idOperacao` | IDs opacos estáveis da solicitação e da operação | Modelo de estado; correlação com histórico |
| `tipo` | `APLICACAO`, `RESGATE` ou `CANCELAMENTO` | Solicitação criada |
| `estado`, `estadoAtual` | Estados das máquinas de aplicação/resgate | Transições permitidas fechadas com o core |
| `valor`, `moeda` | Valor solicitado em `BRL` | Payload validado |
| `previsaoLiquidacao`, `podeCancelar`, `prazoCancelamento` | Previsão; se ainda pode cancelar (estado + liquidação + janela) e até quando | Regra operacional com calendário e fuso (`P08`); liquidado ⇒ `podeCancelar=false` mesmo antes das 17:59 |
| `eventos[].estado/dataHora` | Linha do tempo completa | Registro por transição |
| `idCorrelacao` | Correlação canal → API → core → suporte | Header `X-Correlation-Id` propagado |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 409 `FORA_DA_JANELA` / `ESTADO_INCOMPATIVEL` | Cancelamento ou transição não cabe no estado/janela atual | Aguardar janela ou acompanhar estado atual |
| 409 conflito de idempotência | Mesma chave com payload diferente | Consultar solicitação original; não criar outra |
| 422 `SALDO_INSUFICIENTE` / `ABAIXO_DO_MINIMO` | Regra de negócio na validação | Ajustar valor ou aguardar saldo (US5) |
| 503 `SERVICO_INDISPONIVEL` | Falha temporária | Retry idempotente ou estado consultável |

#### Observabilidade

Tempo entre cada estado, tempo até visibilidade acompanhável, rejeição/falha por código, idempotency key reutilizada, cancelamento concorrente com liquidação e contato “cadê meu dinheiro” vinculado ao tema.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US2-01` a `CA-US2-02` | Integração core + E2E, incluindo fim de semana/feriado | Pendente visível em `P01` com previsão da janela certa. |
| `CA-US2-03` a `CA-US2-04` | Integração de conciliação + contrato da linha do tempo | Transição sem duplicar; eventos ordenados e imutáveis. |
| `CA-US2-05` e `CA-US2-08` | Concorrência/idempotência | Retry, duplo clique, payload conflitante e cancelamento × liquidação determinísticos. |
| `CA-US2-06` a `CA-US2-07` | Contrato de erros/estados (US5) | Cancelamento dentro/fora e rejeição/falha com motivo e próximo passo. |
| `CA-US2-09` | Segurança + cache | Isolamento por conta/cooperativa; cache não esconde recém-aceito. |

#### Definition of Done (DoD) da US2

- [ ] Critérios `CA-US2-01` a `CA-US2-09` verdes, incluindo fim de semana, feriado, retry e concorrência.
- [ ] Máquinas de estado de aplicação e resgate/cancelamento implementadas sem transição fora do contrato; transição inválida é defeito detectável em teste.
- [ ] Contrato de solicitação/linha do tempo e erros no Swagger/collection; idempotência `P06` demonstrada em homologação.
- [ ] Tempo entre estados e tempo até visibilidade instrumentados; alerta para pendente além da previsão.
- [ ] Suporte e cooperativa veem a mesma linha do tempo do cooperado e localizam por `idCorrelacao`.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Estado pendente lido como liquidado — linguagem nomeada, previsão separada de conclusão e teste de compreensão.
- Duplicidade entre pendente e posição — chave de correlação, conciliação e testes de transição.
- Core não expor evento de liquidação/falha — dependência explícita do épico, validar na fatia de diagnóstico.

### US3 — Histórico consolidado de movimentações (E1)

> Como cooperado, quero consultar o histórico consolidado das minhas movimentações, para conferir aplicações, resgates e vencimentos em um só lugar, sem abrir operação por operação nem pedir extrato ao atendimento.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; valor está na reconstrução completa, não em lista parcial. |
| Fatiamento sugerido | A) lista consolidada + filtros básicos · B) cursor, período e estados não finais · C) conciliação com posição e degradação. |
| DoR específico (bloqueantes) | `P05` confirmado, `P13` (retenção) e fonte da verdade histórico × posição definida com dados. |
| Dependências | US2 (eventos/estados), US7 (conciliação/data freshness), `MOVIMENTO` com qualidade. |

#### Contexto

Hoje as movimentações são por operação, com data, descrição e valor; falta reconstruir a trajetória completa por conta, com status, impostos, líquido, filtros, paginação e conciliação com a posição. Extrato por e-mail permanece comprovante/relatório, não substitui a consulta online.

#### Regras de negócio

- Histórico é por cooperativa/conta, consolidando todas as operações de RDC, LCI e LCA, com ordenação estável (mais recente primeiro) e paginação por cursor conforme `P05` (padrão 50, máximo 100).
- Cada item separa data de solicitação, liquidação e lançamento, e traz tipo, estado, bruto, IR, IOF, líquido e moeda.
- Item pendente, rejeitado, falhou ou cancelado aparece com estado e motivo — histórico não mostra só o que deu certo.
- Filtros por produto, operação, tipo, estado e período; filtro inválido retorna erro semântico, não lista vazia silenciosa.
- Histórico concilia com posição e estado: soma de movimentações liquidadas explica a posição, divergência é marcada pela US7.
- Quantidade e PU podem ir no detalhe para conferência, sem sobrecarregar a linguagem do canal.

#### Fluxo principal e exceções

**Fluxo US3 — conferir histórico consolidado**

```mermaid
flowchart TB
    A["Cooperado abre histórico"] --> B["Canal consulta movimentações consolidadas da conta"]
    B --> C["Filtros por produto, operação, tipo, estado e período"]
    C --> D{"Há itens no período?"}
    D -- "Não" --> E["Estado vazio explicado<br/>período consultado e data-base"]
    D -- "Sim" --> F["Lista paginada por cursor<br/>ordem estável, mais recente primeiro"]
    F --> G["Cada item com tipo, estado, bruto, impostos e líquido"]
    G --> H{"Item pendente, rejeitado ou falhou?"}
    H -- "Sim" --> I["Mostrar estado, motivo e link para linha do tempo"]
    H -- "Não" --> J["Mostrar datas de solicitação e liquidação"]
    I --> K{"Quer detalhe da operação?"}
    J --> K
    K -- "Sim" --> L["Detalhe da operação e linha do tempo da solicitação"]
    K -- "Não" --> M["Fim da consulta"]
    E --> M
```

Leitura: lista única por conta, com estado e líquido por item e caminho para a linha do tempo quando algo não concluiu.

| Exceção | Comportamento esperado |
| --- | --- |
| Período sem movimentação | Estado vazio explicado com período consultado e data-base |
| Histórico longo | Cursor e limite P05 (padrão 50, máximo 100); nunca retornar tudo sem limite |
| Movimentação pendente ou falhou | Estado, motivo e link para linha do tempo da US2 |
| Divergência com a posição | Item marcado, alerta operacional e conciliação da US7 |

#### Sequência

O histórico paginado segue [3.1 Consultar posição e histórico](documentos-backend.md#31-consultar-posição-e-histórico) (passos 15 a 19: filtros, `limite`, `cursor`, `proximoCursor` e `dataBase`). O atendimento lê o mesmo histórico em [3.8 Suporte e cooperativa leem a mesma linha do tempo](documentos-backend.md#38-suporte-e-cooperativa-leem-a-mesma-linha-do-tempo) (passos 8 e 9).

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US3-01** **Dado** cooperado com várias operações, **quando** abrir o histórico, **então** vê aplicações, resgates, cancelamentos e vencimentos em lista única por conta, mais recente primeiro, sem abrir operação por operação.
2. **CA-US3-02** **Dado** item do histórico, **quando** exibir, **então** mostra tipo, estado, datas de solicitação/liquidação/lançamento, bruto, IR, IOF, líquido com natureza (estimado ou efetivado) e moeda; resgate liquidado mostra valor efetivado.
3. **CA-US3-03** **Dado** filtro por produto, operação, tipo, estado e período, **quando** consultar, **então** retorna só o recorte pedido e ecoa os filtros aplicados com `dataBase`.
4. **CA-US3-04** **Dado** histórico com mais itens que o limite, **quando** paginar por cursor (`P05`: padrão 50, máximo 100), **então** nenhum item repete ou pula, mesmo com nova movimentação inserida durante a paginação; `limite` acima de 100 retorna `VALOR_INVALIDO`.
5. **CA-US3-05** **Dado** período sem movimentações, **quando** consultar, **então** recebe estado vazio explicado com período e `dataBase` — diferente de erro ou indisponibilidade.
6. **CA-US3-06** **Dado** filtro inválido, período invertido ou maior que o máximo `P05`, **quando** consultar, **então** retorna erro semântico com o campo inválido, nunca lista vazia silenciosa.
7. **CA-US3-07** **Dado** item pendente, rejeitado, falhou ou cancelado, **quando** listar, **então** ele aparece com estado, motivo semântico quando houver e acesso à linha do tempo da US2.
8. **CA-US3-08** **Dado** token de outra conta ou origem indisponível, **quando** consultar, **então** não acessa nem confirma histórico alheio; indisponibilidade é explícita, nunca lista vazia como verdade.

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| Paginação na fronteira | 101 itens, `limite=100`, depois cursor; e `limite=101` | Primeira página com 100, segunda com 1, sem repetir; `limite=101` retorna `VALOR_INVALIDO`. |
| Inserção concorrente | Nova movimentação entra entre a página 1 e a 2 | Cursor mantém a varredura estável: nada repete nem pula na consulta em andamento. |
| Período na fronteira | Movimentação às 23:59:59 do último dia e 00:00:00 do dia seguinte (`America/Sao_Paulo`) | Só a primeira entra no período; fronteira testada com fuso. |
| Histórico longo | Conta com anos de movimentações e filtro combinado produto+estado | Resposta dentro de `P04` com cursor; sem varredura completa no canal. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Latência `P04`; cursor e limite `P05`; cache `P02` com `dataBase` e invalidação por evento. |
| Segurança / privacidade | Autorização por conta/cooperativa; retenção e minimização `P13`; extrato por e-mail não substitui controle de acesso online. |
| Acessibilidade / canal | `P11`; filtros e paginação operáveis por teclado/leitor de tela; estado do item em texto. |
| Degradação | Vazio, desatualizado e indisponível são três respostas distintas e nomeadas. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **GET** `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes` — histórico consolidado com filtros e cursor
- **GET** `/api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` — eventos do item selecionado (`itens[].idSolicitacao`)
- **GET** `/api/v2/operacoes/{idOperacao}/detalhes` — detalhe da operação do item

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| `itens[].idMovimentacao/idOperacao/idSolicitacao` | Correlação movimentação ↔ operação ↔ solicitação | `MOVIMENTO` + modelo de estado |
| `tipo`, `estado` | `APLICACAO`/`RESGATE`/`CANCELAMENTO`/`VENCIMENTO`; `LIQUIDADA`, `ACEITA_PENDENTE_LIQUIDACAO`, `REJEITADA`, `FALHOU`, `CANCELADA` | Estado da US2 |
| `dataSolicitacao`, `dataLiquidacao` | Datas separadas do pedido e da efetivação | Core/liquidação |
| `valorBruto`, `ir`, `iof`, `valorLiquido`, `moeda` | Valores do item em `BRL` | `MOVIMENTO` conciliado |
| `proximoCursor` | Paginação estável | Cursor opaco, limite máximo definido |
| `dataBase` | Data freshness do histórico servido (idade/defasagem do dado) | Modelo canônico/cache com data freshness |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 400 `VALOR_INVALIDO` | Filtro ou cursor inválido | Corrigir filtro e reconsultar |
| 403 `SEM_PERMISSAO` / 404 | Conta ou operação não autorizada/inexistente | Sem vazar existência de dado alheio |
| 503 `SERVICO_INDISPONIVEL` | Origem indisponível | Tentar novamente; não exibir lista vazia como se fosse verdade |

#### Observabilidade

Uso de filtros, profundidade de paginação, latência e idade do dado, itens em estado não final por idade, divergência histórico × posição e contato por conferência de movimentação.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US3-01` a `CA-US3-03` | Contrato + E2E de filtros | Lista única, campos completos e recorte exato. |
| `CA-US3-04` | Integração de paginação concorrente + carga | Cursor estável com inserção; limite na fronteira. |
| `CA-US3-05` a `CA-US3-06` | Contrato de vazio/erro | Vazio explicado; inválido com erro semântico. |
| `CA-US3-07` | Integração de estados (US2/US5) | Não finais visíveis com motivo e linha do tempo. |
| `CA-US3-08` | Segurança + degradação | Isolamento e indisponibilidade explícita. |

#### Definition of Done (DoD) da US3

- [ ] Critérios `CA-US3-01` a `CA-US3-08` verdes, incluindo paginação concorrente e fronteira de período/fuso.
- [ ] Conciliação amostral histórico × posição × conta registrada; divergência cai na trilha da US7, não é escondida.
- [ ] Contrato de movimentações, filtros, cursor e erros no Swagger/collection.
- [ ] Latência, profundidade de paginação e idade do dado instrumentadas; histórico longo dentro de `P04` em teste de carga.
- [ ] Canal diferencia vazio, desatualizado e indisponível com acessibilidade `P11`.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Histórico incompleto lido como completo — data-base e estado por item.
- Performance com histórico longo — cursor, limite, modelo de leitura e teste de carga.
- Retenção de evidência indevida — política de retenção validada por compliance/privacidade.

## E2 — Movimentar com regra clara

**Resultado:** Aplicar e resgatar deixam de ser tentativa e erro.

### Objetivo

Tornar a regra conhecida antes da confirmação (US4) e qualquer bloqueio ou falha explicável e recuperável (US5), separando três situações que hoje parecem iguais: não elegível ainda, pendente de liquidação e falhou.

### Problema e evidência

- Aplicação e resgate retornam `ERRO_GENERICO` e “Operação não concluída”: saldo insuficiente, carência, janela, mínimo e falha técnica viram a mesma experiência.
- Carência, liquidez, janela de liquidação até as 17h e janela de cancelamento são regras legítimas que, sem comunicação, são lidas como dinheiro preso ou erro do sistema.
- Acompanhar e resgatar somam 14 de 26 feedbacks — a quebra está principalmente depois que o cooperado já confiou o dinheiro ao sistema.

### Escopo

- Pré-validação de aplicação e resgate com elegibilidade, líquido estimado, carência e previsão de liquidação antes de confirmar.
- Taxonomia de erros semânticos com código estável, mensagem, `podeTentarNovamente`, próximo passo, data de liberação e correlação.
- Idempotência e retry seguro em aplicação, resgate e cancelamento.

### Não escopo

- Alterar carência, liquidez, mínimo ou janela; prometer resgate fora da regra.
- Resgate automático e agendamento completo de movimentações.
- Recomendação personalizada disfarçada de prévia ou de ordenação de produtos.

### Histórias deste épico

- [US4 · Prévia antes de confirmar](#us4--prévia-de-elegibilidade-e-consequência-antes-de-confirmar-e2)
- [US5 · Bloqueio e erro explicados](#us5--bloqueio-e-falha-com-motivo-e-próximo-passo-e2)

### Dependências

- Regras de elegibilidade e motivos reais de rejeição do core mapeados por produto e cooperativa.
- Taxonomia de erros fechada com produto, compliance, canais e suporte; pré-validação cobre parte, não tudo — a confirmação revalida.
- US2 para a solicitação aceita nascer acompanhável; US6 para a regra do título chegar correta à prévia.

### Métricas e guardrails

| Camada | Métricas | Leitura / sinal |
| --- | --- | --- |
| Guardrail | Promessa fora da regra, líquido lido como garantido, duplicidade por retry, reclamação grave | Nenhuma promessa de liquidez ou valor além da regra e da premissa exibida |
| Jornada | Percentual de erro genérico; recuperação após erro; abandono em aplicar/resgatar; contato por bloqueio não explicado | Erro genérico só como último recurso, sempre com correlação e alerta |
| Resultado | Uso digital bem-sucedido em movimentação, captação líquida e reaplicação | Sem piora de guardrails; separar efeito de taxa e campanha |

### Definition of Ready (DoR) do épico

O épico está ready para refinamento quando: taxonomia de erros e regras de elegibilidade por produto/cooperativa mapeadas, idempotência/concorrência (`P06`/`P08`) fechadas com o core e mensagens aprovadas por compliance/suporte. Sem isso, as US do épico não entram em sprint.

### Definition of Done (DoD) do épico

- [ ] Pré-validação e confirmação usam a mesma regra; divergência entre prévia e aceite é explicada antes de aceitar.
- [ ] Cada código semântico tem mensagem aprovada, próximo passo e teste de contrato.
- [ ] Retry, duplo clique e timeout não duplicam movimentação nem débito.
- [ ] Suporte e cooperativa enxergam o mesmo motivo e a mesma linha do tempo do cooperado.

### US4 — Prévia de elegibilidade e consequência antes de confirmar (E2)

> Como cooperado prestes a aplicar ou resgatar, quero ver antes de confirmar a prévia de elegibilidade, líquido estimado, carência e previsão de liquidação, para decidir sabendo a consequência e não descobrir a regra pelo erro.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; prévia de aplicação e de resgate compartilham a mesma regra. |
| Fatiamento sugerido | A) prévia de aplicação · B) prévia de resgate com líquido · C) revalidação, expiração e divergência prévia × aceite. |
| DoR específico (bloqueantes) | `P07`, `P08`, `P09`/`P10` e regras de mínimo/máximo/limite por produto e cooperativa mapeadas. `P17` bloqueia apenas prometer isenção ou alíquota nova como confirmada; a prévia sai com a regra aplicada e a ressalva. |
| Dependências | Taxonomia de erros da Onda 0, regra do título via `T06`/catálogo essencial, US2 (aceite acompanhável), core de elegibilidade/cálculo. |

#### Contexto

Regra antes do erro: sempre que possível, saldo, mínimo, disponibilidade, janela, carência, elegibilidade, líquido e impostos são conhecidos antes da confirmação, transformando bloqueio surpresa em decisão informada. Pré-validação não reserva saldo nem garante aceite — a confirmação revalida.

#### Regras de negócio

- Pré-validação não movimenta nada, não reserva saldo e não cria solicitação; só informa elegibilidade, consequência e avisos.
- Prévia de aplicação traz mínimo, carência, vencimento, liquidez, janela e previsão de liquidação; prévia de resgate traz bruto, IR, IOF, custos, líquido estimado, data-base do cálculo e previsão.
- Não elegível retorna código semântico, mensagem, data de liberação quando houver e próximo passo — sem botão de confirmar que promete o impossível.
- Se a regra mudar entre prévia e confirmação (saldo, janela, elegibilidade), a confirmação revalida e explica a diferença antes de aceitar.
- Líquido da prévia é estimativa com premissa e data-base; valor efetivado pode diferir e a diferença é explicável no histórico.
- A prévia de aplicação em LCI/LCA usa a regra tributária da data prevista de emissão/integralização (`P17`): se a data prevista cair depois de uma virada de regra, a prévia mostra qual regra aplicou e não promete isenção ou alíquota sem regra confirmada.
- Resgate parcial não excede saldo elegível do lote no momento da aceitação/liquidação.

#### Fluxo principal e exceções

**Fluxo US4 — prévia antes de confirmar**

```mermaid
flowchart TB
    A["Cooperado escolhe aplicar ou resgatar"] --> B["Informa produto ou operação e valor"]
    B --> C["Pré-validação no back-end<br/>saldo, mínimo, janela, carência e elegibilidade"]
    C --> D{"Elegível agora?"}
    D -- "Não" --> E["Motivo semântico, data de liberação<br/>e próximo passo, sem confirmar"]
    E --> B
    D -- "Sim" --> F["Prévia completa"]
    F --> G["Aplicação: carência, vencimento e previsão de liquidação"]
    F --> H["Resgate: bruto, IR, IOF, custos e líquido estimado"]
    G --> I{"Cooperado confirma?"}
    H --> I
    I -- "Não" --> J["Nada é movimentado"]
    I -- "Sim" --> K["Solicitação idempotente"]
    K --> L{"Regra mudou entre prévia e confirmação?"}
    L -- "Sim" --> M["Revalidar e explicar a diferença<br/>antes de aceitar"]
    M --> E
    L -- "Não" --> N["Aceita e acompanhável pela US2"]
```

Leitura: elegibilidade e consequência aparecem antes do compromisso; confirmação revalida porque prévia não é reserva.

| Exceção | Comportamento esperado |
| --- | --- |
| Saldo insuficiente ou abaixo do mínimo | Motivo, mínimo/valor faltante e alternativa segura, sem confirmar |
| Em carência ou fora da janela | Data de liberação ou próxima janela; não prometer liquidez fora da regra |
| Produto indisponível | Indisponibilidade explicada, sem recomendação indevida |
| Regra mudou após a prévia | Revalidar, mostrar o que mudou e pedir nova decisão |

#### Sequência

A prévia e a confirmação da aplicação estão em [3.2 Aplicar, caminho feliz](documentos-backend.md#32-aplicar-caminho-feliz) (passos 2 a 6 e 8 a 13) e as do resgate, com elegibilidade e carência, em [3.3 Resgatar, com elegibilidade e carência](documentos-backend.md#33-resgatar-com-elegibilidade-e-carência) (passos 2 a 5 e 8 a 11). A confirmação sempre revalida saldo, janela e elegibilidade.

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US4-01** **Dada** aplicação elegível, **quando** pedir a prévia, **então** recebe mínimo, carência, vencimento, liquidez, janela, previsão de liquidação e validade da prévia (`P07`), sem criar solicitação nem reservar saldo.
2. **CA-US4-02** **Dado** valor abaixo do mínimo, **quando** pedir prévia de aplicação, **então** recebe `ABAIXO_DO_MINIMO` com mínimo, valor informado e valor faltante, sem caminho de confirmação.
3. **CA-US4-03** **Dado** saldo insuficiente, valor acima do máximo/limite ou fora da janela, **quando** pedir a prévia, **então** recebe o código semântico específico de cada motivo com próximo passo — nunca um erro genérico único para os três.
4. **CA-US4-04** **Dada** operação em carência, **quando** pedir prévia de resgate, **então** recebe `PRODUTO_EM_CARENCIA`, `dataLiberacao` e próximo passo `AGUARDAR_DATA_LIBERACAO`, sem confirmar o impossível.
5. **CA-US4-05** **Dado** resgate elegível, **quando** pedir a prévia, **então** vê bruto, IR, IOF, custos, líquido estimado rotulado como estimativa, premissa, `dataBase` do cálculo e previsão de liquidação antes de confirmar.
6. **CA-US4-06** **Dado** resgate parcial igual ao saldo elegível do lote, **quando** pré-validar, **então** é elegível; um centavo acima do elegível retorna bloqueio semântico com o máximo resgatável.
7. **CA-US4-07** **Dada** prévia exibida, **quando** o cooperado desistir, **então** nada é movimentado, nenhuma solicitação pendente é criada e o saldo não fica reservado.
8. **CA-US4-08** **Dado** saldo, janela ou elegibilidade mudados entre prévia e confirmação (ou prévia expirada em `P07`), **quando** confirmar, **então** o sistema revalida e explica a diferença antes de aceitar; nunca aceita silenciosamente em condição diferente da prévia.
9. **CA-US4-09** **Dada** confirmação elegível com `Idempotency-Key`, **quando** aceitar, **então** a solicitação nasce acompanhável pela US2 com estado e previsão; retry não duplica (`P06`).
10. **CA-US4-10** **Dada** prévia de aplicação em LCI ou LCA, **quando** a data prevista de emissão/integralização cair sob regra tributária diferente da vigente hoje (por exemplo, a virada de 31/12/2026 para 01/01/2027), **então** a prévia usa a regra da data prevista, informa qual regra aplicou e não promete isenção nem alíquota enquanto a regra estiver pendente (`P17`).

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| Mínimo na fronteira | Mínimo ilustrativo de R$ 100,00; prévias de R$ 99,99 e R$ 100,00 | R$ 99,99: `ABAIXO_DO_MINIMO` com faltante de R$ 0,01. R$ 100,00: elegível. Mínimo real vem da regra do título/cooperativa. |
| Resgate parcial no limite | Saldo elegível de R$ 1.000,00; resgates de R$ 1.000,00 e R$ 1.000,01 | Igual ao elegível: prévia ok. Um centavo acima: bloqueio com máximo resgatável. |
| Carência na fronteira | Prévia de resgate na véspera e no instante da liberação | Véspera: `PRODUTO_EM_CARENCIA` com data. No instante: prévia com líquido estimado. |
| Resgate de lote antigo e de lote novo | Resgate parcial de LCI emitida em 2026 e de LCI emitida em 2027 | A prévia usa a regra de cada lote e a informa em `regraTributariaId`; resgatar o lote de 2026 não aplica a regra de 2027. |
| Mudança entre prévia e aceite | Saldo cai após a prévia; confirmação em seguida | Revalidação explica a nova condição antes de aceitar; sem débito surpresa. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Pré-validação p95 conforme `P04`; prévia com `dataBase` e validade `P07`; sem reserva de saldo. |
| Segurança / privacidade | Pré-validação só da própria conta/operação; não vaza saldo ou regra de conta alheia. |
| Acessibilidade / canal | `P11`; motivo de inelegibilidade e líquido estimado em texto, com próximo passo acionável por teclado. |
| Degradação | Regra indisponível na prévia retorna erro semântico temporário da US5, nunca “elegível” presumido. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **POST** `/api/v2/titulos/aplicar/pre-validacao` — valida aplicação antes da confirmação
- **POST** `/api/v2/titulos/resgatar/pre-validacao` — valida elegibilidade e líquido estimado do resgate
- **POST** `/api/v2/titulos/aplicar` — confirma aplicação com idempotência
- **POST** `/api/v2/titulos/resgatar` — confirma resgate com idempotência

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| Entrada aplicação: `numCooperativa`, `numConta`, `idTitulo`, `valor` | Contexto e valor pretendido | Canal autenticado; escopo de aplicação |
| Entrada resgate: `idOperacao`, `valor` | Lote e valor pretendido | Escopo de resgate; lote do cooperado |
| `elegivel`, `codigo`, `mensagem`, `proximoPasso` | Resultado acionável da prévia | Taxonomia da US5 |
| `previsaoLiquidacao`, `dataFimCarencia`, `dataVencimento`, `dataLiberacaoResgate` | Consequência temporal | Regra de produto e calendário |
| `valorBruto`, `irEstimado`, `iofEstimado`, `custos`, `valorLiquidoEstimado`, `dataBaseCalculo` | Consequência financeira estimada | Cálculo com premissa explícita |
| `regraTributariaId` | Regra tributária aplicada na prévia | Aplicação: regra da data prevista de emissão/integralização; resgate: regra do lote (`P17`) |
| `versaoRegra` | Versão da regra de produto usada na prévia, a mesma que o catálogo mostrou (CA-US6-06) | Cadastro de regras do produto |
| `avisos[]` | Ex.: `CARENCIA_ATE_DATA` | Regra do título escolhido na US6 |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 409 `PRODUTO_EM_CARENCIA` / `FORA_DA_JANELA` | Não elegível agora, com data de liberação/próxima janela | Aguardar liberação |
| 422 `SALDO_INSUFICIENTE` / `ABAIXO_DO_MINIMO` / `LIMITE_EXCEDIDO` | Condição financeira não atendida | Ajustar valor ou aguardar saldo |
| 400 `VALOR_INVALIDO` / `PRODUTO_INVALIDO` | Pedido inválido | Corrigir campo |
| 503 `SERVICO_INDISPONIVEL` | Pré-validação indisponível | Tentar novamente; não confirmar às cegas |

#### Observabilidade

Prévias por resultado e código, conversão prévia → confirmação, divergência prévia × aceite, abandono após prévia, líquido estimado × efetivado e contato por bloqueio surpresa.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US4-01` e `CA-US4-07` | Integração sem efeito colateral | Prévia e desistência não criam solicitação nem reservam saldo. |
| `CA-US4-02` a `CA-US4-04` | Contrato de erros por motivo (US5) | Cada inelegibilidade com código, motivo e próximo passo. |
| `CA-US4-05` a `CA-US4-06` | Unitário de cálculo com fixtures `P10` | Líquido estimado e limite do resgate parcial na fronteira. |
| `CA-US4-08` | Integração de revalidação | Mudança de saldo/janela e prévia expirada explicadas antes do aceite. |
| `CA-US4-09` | Integração US2 + idempotência | Aceite acompanhável; retry sem duplicar. |
| `CA-US4-10` | Regra tributária na virada de vigência | Prévia usa a regra da data prevista e a identifica. |

#### Definition of Done (DoD) da US4

- [ ] Critérios `CA-US4-01` a `CA-US4-10` verdes por produto e por cooperativa piloto, incluindo fronteiras de mínimo e resgate parcial.
- [ ] Prévia e confirmação usam a mesma fonte de regra; divergência prévia × aceite é métrica emitida, não descoberta por reclamação.
- [ ] Contrato de pré-validação/confirmação e erros no Swagger/collection; líquido estimado com premissa e `dataBase`.
- [ ] Textos de estimativa, carência e inelegibilidade aprovados por produto/compliance e compreensíveis no canal (`P11`).
- [ ] Abandono após prévia e bloqueio surpresa instrumentados para a validação da solução.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Prévia lida como garantia de aceite ou de líquido — rotular estimativa e revalidar na confirmação.
- Regra divergente por cooperativa — parametrização e piloto com singulares de perfis distintos.
- Pré-validação virar gargalo de performance — medir latência e saturação em pico.

### US5 — Bloqueio e falha com motivo e próximo passo (E2)

> Como cooperado diante de um bloqueio ou falha, quero receber o motivo, o próximo passo e a data de liberação quando houver, para distinguir regra legítima de erro do sistema e saber o que fazer sem abrir chamado.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; a taxonomia é contrato compartilhado, não tela de erro. |
| Fatiamento sugerido | A) envelope + taxonomia dos motivos conhecidos · B) retry, 429 e suporte por correlação · C) governança de código novo e localização. |
| DoR específico (bloqueantes) | Inventário de motivos reais do core mapeado código a código; `P14` (rate limit) e mensagens aprovadas por compliance/suporte. |
| Dependências | Core (motivos reais), taxonomia de erros da Onda 0 (a mesma usada na prévia da US4), suporte (runbook por correlação). |

#### Contexto

Hoje `ERRO_GENERICO` mistura regra legítima, problema corrigível e falha técnica na mesma experiência. A taxonomia semântica é contrato: código estável para o canal e para métrica, mensagem simples para o cooperado, correlação para o suporte.

#### Regras de negócio

- Todo erro relevante traz `codigo` estável, `mensagem` em linguagem simples, `podeTentarNovamente`, `proximoPasso`, `dataLiberacao` quando houver e `idCorrelacao`, no envelope único `{mensagens, resultado}` — com uma única exceção: o `409 SOLICITACAO_JA_LIQUIDADA` traz em `resultado` o estado final da solicitação, para o canal encerrar a corrida sem nova consulta.
- Código não muda com `Accept-Language`; mensagem localizada não altera semântica nem HTTP status.
- Erro de regra (carência, janela, mínimo, saldo, limite) é distinguível de falha temporária (retry seguro) e de falha definitiva (suporte).
- `ERRO_GENERICO` só como último recurso, sempre com correlação, alerta operacional e contagem como defeito de taxonomia.
- Erro de autorização não revela existência nem dado de outra conta/operação; sessão inválida pede reautenticação.
- 429 de rate limit é tratado com backoff e idempotência, sem duplicar movimentação.

#### Fluxo principal e exceções

**Fluxo US5 — bloqueio, falha e recuperação**

```mermaid
flowchart TB
    A["Tentativa de aplicar, resgatar, cancelar ou consultar"] --> B{"Resultado"}
    B -- "Regra legítima impede" --> C["Erro semântico de regra<br/>carência, janela, mínimo, saldo ou limite"]
    B -- "Falha temporária" --> D["Erro semântico temporário<br/>podeTentarNovamente igual a verdadeiro"]
    B -- "Falha definitiva" --> E["Erro semântico definitivo<br/>suporte com ID de correlação"]
    B -- "Sem permissão" --> F["Não revelar existência nem dado de outra conta"]
    C --> G["Mensagem simples,<br/>próximo passo e data de liberação se houver"]
    D --> H["Retry idempotente ou estado consultável<br/>sem duplicar movimentação"]
    E --> G
    G --> I{"Cooperado consegue se recuperar sozinho?"}
    I -- "Sim" --> J["Corrige, aguarda liberação ou conclui"]
    I -- "Não" --> K["Suporte diagnostica pelo ID de correlação<br/>com a mesma linha do tempo"]
    H --> J
```

Leitura: cada classe de erro tem recuperação própria — corrigir, aguardar, tentar de novo com segurança ou acionar suporte com correlação.

| Exceção | Comportamento esperado |
| --- | --- |
| Fora da janela/fim de semana | Próxima janela e previsão, não “tente mais tarde” genérico |
| Timeout | Retry idempotente ou estado consultável da US2 |
| Produto indisponível | Motivo e alternativas sem recomendação indevida |
| Falha de carga/conciliação | Estado acompanhável mantido e operação alertada (US7) |

#### Sequência

O bloqueio por carência e por regra de saldo está em [3.3 Resgatar, com elegibilidade e carência](documentos-backend.md#33-resgatar-com-elegibilidade-e-carência) (passos 12 a 16: `409 PRODUTO_EM_CARENCIA` e `422`). A falha técnica com nova tentativa segura e a mesma chave de idempotência está em [3.5 Falha e nova tentativa segura](documentos-backend.md#35-falha-e-nova-tentativa-segura) (passos 4 a 15). A recusa do cancelamento depois da liquidação está em [3.4 Cancelar e a corrida com a liquidação](documentos-backend.md#34-cancelar-e-a-corrida-com-a-liquidação) (passos 8 a 12), cujo diagrama também está na [US2](#us2--estado-e-linha-do-tempo-da-solicitação-e1).

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US5-01** **Dado** qualquer motivo conhecido de bloqueio em aplicar, resgatar ou cancelar, **quando** a operação for recusada, **então** retorna código semântico próprio no envelope único `{mensagens, resultado}` — motivo conhecido nunca retorna `ERRO_GENERICO`.
2. **CA-US5-02** **Dado** bloqueio por carência, janela, mínimo ou saldo, **quando** responder, **então** informa respectivamente data de liberação, próxima janela, valor faltante ou alternativa segura, com `proximoPasso` acionável.
3. **CA-US5-03** **Dada** falha temporária, **quando** responder, **então** `podeTentarNovamente=true` e o retry com a mesma `Idempotency-Key` não duplica movimentação nem débito.
4. **CA-US5-04** **Dada** falha definitiva, **quando** responder, **então** `podeTentarNovamente=false`, próximo passo é suporte e o `idCorrelacao` localiza a ocorrência com o mesmo motivo e linha do tempo que o cooperado viu.
5. **CA-US5-05** **Dado** erro de autorização ou sessão inválida, **quando** responder, **então** não confirma existência nem dado de conta/operação alheia; sessão inválida pede reautenticação (`NAO_AUTENTICADO`).
6. **CA-US5-06** **Dado** rate limit atingido, **quando** responder 429 `MUITAS_REQUISICOES`, **então** traz `Retry-After` e o cliente aguarda com backoff sem duplicar a solicitação (`P14`).
7. **CA-US5-07** **Dado** `Accept-Language` diferente, **quando** o mesmo erro ocorrer, **então** código e HTTP status permanecem idênticos e só a mensagem muda; a mensagem nunca expõe dado sensível nem regra interna.
8. **CA-US5-08** **Dado** motivo ainda não mapeado, **quando** ocorrer, **então** `ERRO_GENERICO` só aparece como último recurso, com `idCorrelacao`, alerta operacional e contagem como defeito de taxonomia até ganhar código próprio.

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| Carência × falha técnica | Resgate em carência e, separadamente, timeout do core | Carência: 409 `PRODUTO_EM_CARENCIA` sem retry. Timeout: erro temporário com `podeTentarNovamente=true`. Experiências distintas. |
| Mínimo com faltante | Aplicação R$ 0,01 abaixo do mínimo | `ABAIXO_DO_MINIMO` informa mínimo e faltante de R$ 0,01; sem solicitação criada. |
| 429 com retry | Cliente repete POST após `Retry-After` com a mesma chave | Uma única movimentação; resposta coerente com a solicitação original. |
| Conta alheia | Consulta de operação de outra conta com ID válido | Resposta não confirma existência nem traz campo da operação. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Erro não pode custar mais que o sucesso: latência `P04` também nos caminhos de recusa; 429 protege saturação (`P14`). |
| Segurança / privacidade | Minimização da mensagem; sem vazamento de existência, saldo ou regra interna; correlação sem dado sensível. |
| Acessibilidade / canal | `P11`; erro anunciado por leitor de tela com motivo e próximo passo, sem depender só de cor. |
| Degradação | Temporário × definitivo sempre distinguíveis; genérico é defeito contado, não comportamento normal. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **POST** `/api/v2/titulos/aplicar` — erros semânticos de aplicação
- **POST** `/api/v2/titulos/resgatar` — erros semânticos de resgate
- **POST** `/api/v2/solicitacoes/{idSolicitacao}/cancelamento` — erros de janela/estado do cancelamento
- **POST** `/api/v2/titulos/aplicar/pre-validacao` — mesma taxonomia na prévia (US4)
- **POST** `/api/v2/titulos/resgatar/pre-validacao` — mesma taxonomia na prévia (US4)

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| `codigo` | Código estável da taxonomia | Contrato versionado; métrica por código |
| `mensagem` | Texto simples e acionável | Aprovado por produto/compliance/suporte |
| `podeTentarNovamente`, `proximoPasso` | Recuperação esperada | Regra de negócio/operação |
| `dataLiberacao` | Quando a regra libera, se houver | Carência/janela do produto |
| `idCorrelacao` | Diagnóstico ponta a ponta | `X-Correlation-Id` propagado |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 400 `VALOR_INVALIDO`, `PRODUTO_INVALIDO` | Pedido malformado/inválido | Corrigir campo |
| 401 `NAO_AUTENTICADO` / 403 `SEM_PERMISSAO` | Sessão ou autorização insuficiente | Reautenticar; sem vazar dado |
| 404 `RECURSO_NAO_ENCONTRADO` | Inexistente ou não revelável | Voltar à posição |
| 409 `PRODUTO_EM_CARENCIA`, `FORA_DA_JANELA`, `ESTADO_INCOMPATIVEL` | Regra/estado impede agora | Aguardar liberação/janela |
| 422 `SALDO_INSUFICIENTE`, `ABAIXO_DO_MINIMO`, `LIMITE_EXCEDIDO` | Regra financeira não atendida | Ajustar valor/aguardar saldo |
| 429 `MUITAS_REQUISICOES` / 503 `SERVICO_INDISPONIVEL` | Rate limit ou falha temporária | Backoff (o `429` traz `Retry-After`) e retry idempotente |

#### Observabilidade

Erro por código, endpoint, cooperativa, produto e horário; percentual de erro genérico; recuperação após erro; tempo até resolução com suporte; alerta para código novo ou genérico.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US5-01` a `CA-US5-02` | Contrato código × HTTP × mensagem × próximo passo | Matriz completa dos motivos conhecidos verde. |
| `CA-US5-03` e `CA-US5-06` | Retry/idempotência e rate limit | 429/503/timeout sem duplicar movimentação. |
| `CA-US5-04` | E2E de suporte por correlação | Suporte encontra e vê o mesmo motivo/linha do tempo. |
| `CA-US5-05` e `CA-US5-07` | Segurança + localização | Sem vazamento; código/status estáveis entre idiomas. |
| `CA-US5-08` | Observabilidade/governança | Motivo novo alerta e entra na fila de taxonomia. |

#### Definition of Done (DoD) da US5

- [ ] Critérios `CA-US5-01` a `CA-US5-08` verdes; matriz código × HTTP × mensagem × próximo passo coberta por teste de contrato.
- [ ] Todo motivo real do core mapeado; percentual de `ERRO_GENERICO` instrumentado com alerta e dono de taxonomia.
- [ ] Mensagens aprovadas por compliance/suporte e exibidas no canal com acessibilidade `P11`.
- [ ] Runbook por `idCorrelacao` publicado e testado com suporte em homologação.
- [ ] Código novo só entra com contrato, mensagem, métrica e teste — governança registrada no handoff.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Mensagem prometer o que a regra não permite — revisão com compliance e suporte.
- Taxonomia crescer sem governança — código novo exige contrato, mensagem e métrica.
- Detalhe de erro vazar dado sensível — minimização e revisão de segurança.

## E3 — Decidir e confiar no dado

**Resultado:** A escolha do título e o número exibido merecem confiança.

### Objetivo

Permitir comparar RDC, LCI e LCA além da taxa bruta (US6) e sustentar todos os números exibidos com data freshness explícita, conciliação e rastreabilidade (US7) — pré-requisito de confiança dos demais épicos.

### Problema e evidência

- Informação de produto insuficiente é um dos três mecanismos que concentram 13 de 26 feedbacks; títulos disponíveis expõem poucos atributos e a escolha recai sobre a taxa bruta.
- Baixa performance em endpoints de renda fixa, lentidão em pico e carga D1: cache sem data freshness entregaria dado velho mais rápido.
- Garantia, custo, tributação e risco mal comunicados criam risco de conduta e de promessa além do regulamento (FGCoop até R$ 250 mil por CPF/CNPJ por instituição, conforme regulamento).

### Escopo

- Catálogo comparável com mínimo, carência, vencimento, liquidez, tributação, custos, risco, emissor, garantia e elegibilidade.
- Data freshness explícita: data-base e idade do dado em toda posição, cache com TTL, invalidação por evento e degradação transparente.
- Conciliação entre posição, movimento, liquidação e conta, com divergência visível, alerta e trilha para suporte e auditoria.

### Não escopo

- Simulador completo de cenários futuros e recomendação personalizada sem suitability.
- Novos produtos (Tesouro Direto, LF, fundos) e redução definitiva do valor mínimo nesta etapa.
- Cache como correção única de performance sem diagnóstico de latência, erro e saturação.

### Histórias deste épico

- [US6 · Comparar RDC, LCI e LCA](#us6--comparar-rdc-lci-e-lca-além-da-taxa-bruta-e3)
- [US7 · Data freshness, conciliação e rastreabilidade](#us7--data-freshness-conciliação-e-rastreabilidade-do-dado-e3)

### Dependências

- Conteúdo de produto validado por produto/compliance: garantia, custo e imposto não são texto livre do canal.
- Fonte da verdade de posição, movimentação, estado e cálculo; limites de idade do dado e de cache definidos a partir da linha de base, sem SLA inventado.
- Observabilidade por endpoint, cooperativa, produto e horário; runbook de divergência e de indisponibilidade.

### Métricas e guardrails

| Camada | Métricas | Leitura / sinal |
| --- | --- | --- |
| Guardrail | Garantia superprometida, comparação virando recomendação, dado de outro cooperado exposto, divergência sem explicação | Textos validados; autorização e minimização testadas |
| Jornada | Idade da posição exibida; sucesso em comparar e entender bruto × líquido; reclamação por atraso | Idade máxima monitorada; data-base sempre visível |
| Resultado | Captação líquida qualificada, reaplicação, NPS e digital | Qualidade da decisão antes de volume; não ler sem guardrail e jornada |

### Definition of Ready (DoR) do épico

O épico está ready para refinamento quando: conteúdo de produto e garantia aprovado (`P16`), fontes de data freshness/conciliação e responsáveis por alerta nomeados, `P12`/`P13` fechados antes do piloto. Sem isso, as US do épico não entram em sprint.

### Definition of Done (DoD) do épico

- [ ] Catálogo e textos de risco, garantia, custo e líquido aprovados por compliance.
- [ ] Cache invalida após aplicação, resgate, cancelamento e carga; estado recém-aceito nunca fica escondido.
- [ ] Divergência gera estado visível, alerta e responsável; número divergente não é exibido como certo.
- [ ] Painéis de data freshness, erro, latência e divergência operando no piloto com critério de pausa/reversão.

### US6 — Comparar RDC, LCI e LCA além da taxa bruta (E3)

> Como cooperado escolhendo onde aplicar, quero comparar RDC, LCI e LCA por valor mínimo, carência, liquidez, tributação, custo e garantia, para escolher pelo que recebo líquido e quando posso resgatar, e não só pela taxa bruta.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; comparação é educação/transparência, não recomendação. |
| Fatiamento sugerido | A) catálogo com campos comparáveis · B) elegibilidade, garantia e tributação explicadas · C) versão/data freshness do catálogo e acessibilidade da comparação. |
| DoR específico (bloqueantes) | `P16` (garantia) e textos de risco/custo/imposto aprovados por compliance. `P17` bloqueia apenas exibir a alíquota nova como confirmada; o catálogo mostra a regra e a ressalva. Método e corpo de `titulos/disponiveis` já decididos em `P15`. |
| Dependências | Produto/compliance (conteúdo versionado), regra do título via `T06`/catálogo essencial (a mesma usada na prévia da US4), canal (destaque visual combinado). |

#### Contexto

Informação de produto insuficiente faz a escolha recair sobre nome, mínimo, taxa e indexador. Comparação é educação e transparência, não recomendação personalizada: ordenação e destaque não podem induzir escolha sem suitability quando houver recomendação direcionada.

#### Regras de negócio

- Cada título disponível traz emissor, mínimo (e máximo se houver), indexador e percentual, taxa bruta anual, vencimento/prazo, carência, liquidez após carência, tributação, custos, risco em linguagem simples, garantia e janela de liquidação.
- Garantia informa tipo (ex.: FGCoop), limite e observação do regulamento/elegibilidade — nunca cobertura total ou para qualquer produto.
- Diferença entre bruto e líquido é explicada no contexto do título; tributação de RDC, LCI e LCA aparece antes da aplicação, não só no resgate.
- A tributação exibida no catálogo é a regra vigente na data de emissão do título (`P17`); quando houver mudança já em lei, mas ainda pendente de regulamentação ou de início de vigência, o canal diz isso com a data de consulta, sem tratá-la como regra vigente.
- Produto fora de oferta é omitido do catálogo; produto em oferta com cooperado não elegível aparece desabilitado com motivo, sem ação de aplicar, recomendação indevida ou promessa de rentabilidade.
- Conteúdo de produto é validado e versionado por produto/compliance; canal não inventa texto de garantia, custo ou imposto.
- Escolher um título leva à prévia da US4 com a regra daquele título; comparação não substitui simulador nem suitability.

#### Fluxo principal e exceções

**Fluxo US6 — comparar e escolher título**

```mermaid
flowchart TB
    A["Cooperado quer investir"] --> B["Canal lista RDC, LCI e LCA disponíveis"]
    B --> C["Cada título com mínimo, carência, vencimento,<br/>liquidez, tributação, custos, risco e garantia"]
    C --> D{"Produto disponível e elegível?"}
    D -- "Não" --> E["Motivo de indisponibilidade<br/>sem recomendação indevida"]
    D -- "Sim" --> F["Cooperado compara além da taxa bruta"]
    F --> G["Diferença entre bruto e líquido explicada"]
    G --> H{"Escolheu um título?"}
    H -- "Não" --> I["Continua comparando ou sai sem aplicar"]
    H -- "Sim" --> J["Segue para prévia da US4<br/>com a regra do título escolhido"]
    E --> I
```

Leitura: comparação completa antes da prévia; indisponibilidade explicada e nenhuma recomendação disfarçada.

| Exceção | Comportamento esperado |
| --- | --- |
| Emissão encerrada ou suspensa | Indisponibilidade explicada, alternativas apenas informativas |
| Cooperado não elegível ao título | Motivo de elegibilidade sem expor regra interna sensível |
| Garantia não aplicável ao instrumento | Dizer explicitamente, sem sugerir cobertura |
| Catálogo desatualizado | Data-base do catálogo visível; cache com data freshness da US7 |

#### Sequência

A consulta do catálogo, o cache com `dataBase`, os campos comparáveis, a elegibilidade por cooperado e a prévia depois da escolha estão em [3.9 Comparar títulos](documentos-backend.md#39-comparar-títulos) (passos 2 a 10 para a consulta e o cache, 11 e 12 para a comparação, 13 a 16 para a prévia).

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US6-01** **Dado** cooperado comparando títulos, **quando** listar RDC, LCI e LCA, **então** cada título traz no mesmo contrato emissor, mínimo e máximo quando houver, indexador/percentual, taxa bruta anual, prazo/vencimento, carência, liquidez após carência, tributação, custos, risco em linguagem simples, garantia e janela de liquidação.
2. **CA-US6-02** **Dado** título indisponível para todos (fora de oferta), **quando** listar o catálogo, **então** ele é **omitido** da lista — decisão fechada, sem alternativa “aparece ou some”.
3. **CA-US6-03** **Dado** título em oferta mas cooperado não elegível, **quando** listar, **então** ele aparece visível e desabilitado, com motivo de inelegibilidade e sem ação de aplicar.
4. **CA-US6-04** **Dado** título com garantia, **quando** exibir, **então** tipo, limite e observação de elegibilidade/regulamento (`P16`) aparecem juntos; nenhum texto promete cobertura total ou além do regulamento.
5. **CA-US6-05** **Dado** comparação entre títulos com tributações diferentes, **quando** exibir, **então** a diferença entre bruto e líquido é explicada antes da aplicação, sem promessa de rentabilidade e sem ordenação/destaque que funcione como recomendação personalizada sem suitability.
6. **CA-US6-06** **Dado** título escolhido no catálogo, **quando** abrir a prévia da US4, **então** carência, vencimento, tributação e garantia são os da mesma versão de regra do catálogo, sem divergência.
7. **CA-US6-07** **Dado** catálogo servido de cache ou conteúdo vencido, **quando** responder, **então** traz `dataBase` e versão do conteúdo; conteúdo vencido é marcado como desatualizado, nunca servido como atual (`P02`).
8. **CA-US6-08** **Dado** cooperado usando leitor de tela ou só teclado, **quando** comparar, **então** todos os campos comparáveis e o motivo de inelegibilidade são acessíveis em texto, sem depender só de cor ou posição (`P11`).
9. **CA-US6-09** **Dado** catálogo com LCI/LCA de datas de emissão sob regras tributárias diferentes, **quando** comparar, **então** a tributação aparece por título com a regra e a data de vigência, a ressalva de mudança em lei pendente de regulamentação ou de início de vigência quando houver (`P17`) e a comparação líquida usa a mesma regra de cada título.

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| Indisponível × não elegível | LCA fora de oferta; RDC em oferta para outra faixa de cooperado | LCA some da lista. RDC aparece desabilitado com motivo e sem botão de aplicar. |
| Garantia sem superpromessa | Título com garantia FGCoop conforme `P16` | Tipo, limite e elegibilidade juntos; texto não afirma cobertura ilimitada. |
| Bruto × líquido | RDC tributável e LCI/LCA com tributação própria, mesma taxa bruta ilustrativa | Comparação mostra tributação e efeito no líquido antes da escolha, sem declarar “melhor” pelo cooperado. |
| Mesmo título, datas de emissão em regras diferentes | LCI de emissão até 2026 e LCI de emissão a partir de 2027, mesma taxa ilustrativa | Cada título mostra a sua regra e a data de vigência; a comparação líquida usa a regra de cada um. |
| Catálogo vencido | Regra de carência muda e o cache ainda tem a versão anterior | Resposta marca desatualizado ou invalida (`P02`); prévia não usa regra velha silenciosamente. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Latência `P04`; cache de catálogo `P02` com versão e invalidação quando regra/disponibilidade muda. |
| Segurança / privacidade | Elegibilidade calculada sem expor critério interno sensível; comparação não coleta perfil para recomendação sem governança. |
| Acessibilidade / canal | `P11`; líquido, carência e liquidez com destaque equivalente ao da taxa bruta, combinado com o canal. |
| Degradação | Catálogo indisponível/desatualizado é nomeado; nenhum título é aplicável a partir de dado vencido sem revalidação na US4. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **POST** `/api/v2/titulos/disponiveis` — modalidades RDC, LCI e LCA com regra, informação mínima e elegibilidade; corpo `{idCliente, numCooperativa, numConta}` (`P15` decidido, preservando o recurso do case)
- **POST** `/api/v2/titulos/aplicar/pre-validacao` — prévia do título escolhido (US4)

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| `idTitulo`, `tipo`, `nome`, `emissor` | Identidade do título e devedor/emissor | Catálogo validado |
| `valorMinimo` (e máximo), `moeda` | Ticket de entrada | Regra por produto/cooperativa |
| `indexador`, `percentualIndexador`, `taxaBrutaAnual` | Remuneração contratada | Não confundir com rentabilidade realizada |
| `dataVencimento`, `dataFimCarencia`, `liquidezAposCarencia` | Prazo, carência e liquidez | Regra do título |
| `tributacao`, `custos[]`, `riscoResumo` | Imposto, custo e risco simples | Compliance/produto |
| `garantia.tipo/limite/observacao` | Cobertura aplicável e limite | Regulamento FGCoop/elegibilidade |
| `regraTributariaId` | Regra tributária do título pela data de emissão | Cadastro tributário (`P17`) |
| `versaoRegra` | Versão da regra de produto do título; a prévia da US4 devolve a mesma (CA-US6-06). Valor de exemplo, ilustrativo | Cadastro de regras do produto (produto + compliance) |
| `janelaLiquidacao`, `elegivel`, `dataBase` | Janela, elegibilidade e data freshness | Core + data freshness da US7 |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 400 `PRODUTO_INVALIDO` | Título inexistente na prévia | Voltar ao catálogo atualizado |
| 409 `FORA_DA_JANELA` | Fora da janela de aplicação | Mostrar próxima janela |
| 503 `SERVICO_INDISPONIVEL` | Catálogo indisponível | Não exibir catálogo velho como atual |

#### Observabilidade

Consulta e comparação por produto, escolha após comparação, abandono, divergência catálogo × prévia, idade do catálogo servido e contato por garantia/custo/imposto mal entendido.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US6-01` e `CA-US6-05` | Contrato de catálogo + revisão de conduta | Campos comparáveis completos; bruto × líquido sem recomendação indevida. |
| `CA-US6-02` a `CA-US6-03` | Contrato/E2E de disponibilidade e elegibilidade | Omitido × desabilitado com motivo, sem caminho de aplicação. |
| `CA-US6-04` | Revisão compliance + contrato | Garantia com tipo, limite e elegibilidade aprovados. |
| `CA-US6-06` a `CA-US6-07` | Integração catálogo × prévia × cache | Mesma versão de regra; vencido marcado. |
| `CA-US6-08` | Acessibilidade | Comparação completa por teclado/leitor de tela. |
| `CA-US6-09` | Regra tributária por emissão no comparativo | Regra e vigência por título; mudança pendente sinalizada. |

#### Definition of Done (DoD) da US6

- [ ] Critérios `CA-US6-01` a `CA-US6-09` verdes, incluindo a decisão omitido × desabilitado sem ambiguidade.
- [ ] Catálogo, prévia (US4) e posição (US1) com a mesma regra de carência, tributação e garantia por título, demonstrado em homologação.
- [ ] Textos de risco, garantia, custo e imposto aprovados e versionados por produto/compliance (`P16`).
- [ ] Contrato de títulos disponíveis no Swagger/collection como `POST` com corpo `{idCliente, numCooperativa, numConta}` (`P15`).
- [ ] Divergência catálogo × prévia e idade do catálogo instrumentadas; escolha só por taxa bruta monitorada na validação.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Comparação virar recomendação sem suitability — separar educação, comparação e recomendação com governança de conduta.
- Garantia superprometida — tipo, limite, elegibilidade e observação sempre juntos.
- Escolha só por taxa bruta persistir — líquido, carência e liquidez com mesmo destaque visual combinados com o canal.

### US7 — Data freshness, conciliação e rastreabilidade do dado (E3)

> Como operação e suporte da cooperativa, quero enxergar a data freshness, a conciliação e a rastreabilidade de cada dado exibido ao cooperado, para detectar e corrigir divergência antes de virar reclamação e responder com a mesma linha do tempo que ele vê.

#### Ficha de qualidade (INVEST, fatiamento e DoR)

| Item | Definição |
| --- | --- |
| Tamanho / INVEST | Ampla por decisão de trade-off; persona é operação/suporte, valor é confiança no dado das demais US. |
| Fatiamento sugerido | A) data-base, TTL e invalidação · B) conciliação e divergência · C) suporte/rastreabilidade e guardrails do piloto. |
| DoR específico (bloqueantes) | `P03`, `P12`, `P13` e responsáveis por alerta/correção nomeados por tipo de divergência. |
| Dependências | Dados/core/liquidação (eventos e cargas), SRE (painéis/alertas), suporte/cooperativas (runbook). |

#### Contexto

Sem data freshness e conciliação, posição completa pode exibir número velho com cara de novo. Latência, disponibilidade e data freshness são três problemas diferentes: API rápida pode retornar dado velho, e cache subordinado a data freshness é regra, não otimização opcional.

#### Regras de negócio

- Toda posição e histórico servidos trazem data-base e idade do dado; idade máxima e alerta seguem `P03`, com horário esperado da carga como TBD bloqueante — sem SLA inventado.
- Cache conforme `P02` (posição/histórico TTL 60 s proposto, catálogo 300 s), `ETag` em consultas condicionais (`304` sem corpo quando o `If-None-Match` coincide) e invalidação por evento após aplicação, resgate, cancelamento e carga; estado de solicitação não fica preso em cache velho.
- Conciliação confere posição, movimento, liquidação e conta; divergência marca o dado, não o exibe como certo, alerta operação e gera trilha com correlação.
- Degradação é transparente: origem atrasada ou indisponível mostra data-base/estado, nunca zero ou lista vazia como verdade.
- Suporte e cooperativa consultam a mesma linha do tempo, estado e motivo do cooperado, localizando por ID de correlação, solicitação ou operação.
- Logs, métricas e traces sem token nem payload financeiro completo sem necessidade; minimização e retenção validadas.

#### Fluxo principal e exceções

**Fluxo US7 — data freshness, conciliação e alerta**

```mermaid
flowchart TB
    A["Evento de liquidação, carga ou movimentação"] --> B["Atualizar estado e modelo canônico"]
    B --> C["Conciliar POSICAO, MOVIMENTO,<br/>liquidação e conta"]
    C --> D{"Conferiu sem divergência?"}
    D -- "Sim" --> E["Publicar posição com data-base<br/>invalidar cache afetado"]
    D -- "Não" --> F["Marcar divergência, não exibir como certo<br/>alertar operação com correlação"]
    F --> G["Corrigir ou reprocessar"]
    G --> C
    E --> H["Medir idade do dado servido<br/>latência, erro e saturação por endpoint"]
    H --> I{"Idade ou erro acima do limite?"}
    I -- "Sim" --> J["Degradar com transparência<br/>data-base visível e alerta operacional"]
    I -- "Não" --> K["Dado confiável para US1, US3 e suporte"]
    J --> K
```

Leitura: dado só é publicado como confiável depois de conciliar; divergência e atraso são estados visíveis e operáveis, não silêncio.

| Exceção | Comportamento esperado |
| --- | --- |
| Falha de carga D1/D0 | Manter estado acompanhável, data-base antiga visível e alerta operacional |
| Cache desatualizado | Invalidar ou buscar dado atualizado; nunca esconder operação recém-aceita |
| Divergência de conciliação | Não exibir como certo; registrar, escalar e corrigir/reprocessar |
| Pico de latência/erro | Degradar com transparência e medir saturação por endpoint |

#### Sequência

A conciliação, a divergência e a medição da idade do dado estão em [3.7 Liquidação e conciliação](documentos-backend.md#37-liquidação-e-conciliação) (passos 4 a 11). O registro na borda e a conciliação sem eventos do core estão em [3.6 Plano B: o core não envia eventos](documentos-backend.md#36-plano-b-o-core-não-envia-eventos) (passos 6 a 10). A posição servida com `situacaoDataFreshness` está em [3.1 Consultar posição e histórico](documentos-backend.md#31-consultar-posição-e-histórico), e o suporte lendo a mesma linha do tempo, em [3.8 Suporte e cooperativa leem a mesma linha do tempo](documentos-backend.md#38-suporte-e-cooperativa-leem-a-mesma-linha-do-tempo).

#### Critérios de aceite numerados (Dado / Quando / Então)

1. **CA-US7-01** **Dada** movimentação aceita, **quando** consultar posição ou histórico, **então** o pendente aparece mesmo se o cache da posição final ainda não invalidou (`P01`/`P02`).
2. **CA-US7-02** **Dada** qualquer resposta de leitura, **quando** responder, **então** traz `dataBase` e idade do dado; acima do limite `P03` gera `estadoPosicao: DESATUALIZADA` (com `situacaoDataFreshness: DEFASADO`), alerta operacional e degradação transparente no canal.
3. **CA-US7-03** **Dado** evento de aplicação, resgate, cancelamento ou carga, **quando** ele ocorrer, **então** o cache afetado é invalidado e a leitura seguinte não serve estado anterior ao evento além do TTL `P02`.
4. **CA-US7-04** **Dada** divergência entre posição, movimento, liquidação e conta acima da tolerância `P09`, **quando** conciliar, **então** o dado é marcado `estadoPosicao: DIVERGENTE`, não é exibido como certo, e gera alerta com `idCorrelacao` e responsável.
5. **CA-US7-05** **Dada** carga atrasada, falha de carga ou reprocessamento, **quando** reexecutar, **então** posição e histórico não duplicam e a trilha registra tentativa, resultado e correção.
6. **CA-US7-06** **Dada** origem atrasada ou indisponível, **quando** consultar, **então** a resposta mostra último estado válido com data-base ou `estadoPosicao: INDISPONIVEL` explícito — nunca zero ou lista vazia como verdade.
7. **CA-US7-07** **Dado** suporte ou cooperativa com `idCorrelacao`, solicitação ou operação, **quando** consultar, **então** vê os mesmos eventos, estados e motivos do cooperado, com acesso auditado e minimização (`P13`).
8. **CA-US7-08** **Dado** piloto em andamento, **quando** monitorar diariamente guardrails, erro, data freshness, contato e reclamação, **então** divergência, duplicidade ou reclamação grave aciona o critério combinado de pausa, correção ou reversão.

#### Exemplos e valores de borda

| Cenário | Entrada | Resultado esperado |
| --- | --- | --- |
| TTL na fronteira | Leituras aos 59 s, 60 s e 61 s de idade de cache (`P02`), com e sem evento no meio | Dentro do TTL serve com data-base; evento invalida antes; após o TTL busca dado atualizado ou marca idade. |
| Divergência na tolerância | Diferenças de R$ 0,01 e R$ 0,02 por operação (`P09`) | R$ 0,01 dentro da tolerância registrada; R$ 0,02 marca `DIVERGENTE` e alerta. |
| Carga atrasada | Carga não conclui até horário esperado + 30 min (`P03`) | Posição vira `DESATUALIZADA` com data-base visível e alerta; pendente continua visível. |
| Reprocessamento | Mesma carga executada duas vezes após falha | Posição/histórico idênticos aos de uma execução; trilha mostra as duas tentativas. |

#### Requisitos não funcionais

| Dimensão | Requisito |
| --- | --- |
| Performance / data freshness | Latência, data freshness e disponibilidade medidos separados (`P03`/`P04`/`P12`); API rápida com dado velho conta como falha de data freshness. |
| Segurança / privacidade | Acesso de suporte auditado e mínimo necessário; logs sem token/payload completo; retenção `P13`. |
| Acessibilidade / canal | Estados de degradação comunicados em texto acessível (`P11`), não só por cor/ícone. |
| Degradação | Cache subordinado a data freshness: melhorar latência piorando idade do dado sem sinalizar é defeito. |

#### Contrato de API — /api/v2 preservando os recursos do case (exceto o cancelamento)

- **GET** `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao` — posição com `dataBase` e `idadeDadoSegundos`
- **GET** `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes` — histórico conciliado com data-base
- **GET** `/api/v2/solicitacoes/{idSolicitacao}` — estado consultável por suporte
- **GET** `/api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` — mesma linha do tempo do cooperado

#### Dados e campos

| Campo | Semântica | Origem / regra |
| --- | --- | --- |
| `dataBase`, `idadeDadoSegundos` | Data freshness do dado servido; idade/defasagem do dado (data age/lag). Acima do limite `P03`, `mensagens` traz `DATA_FRESHNESS_ESTADO`, `estadoPosicao` é `DESATUALIZADA` e `situacaoDataFreshness` é `DEFASADO` | Modelo canônico/cache |
| `estado` da posição/operação | Atualizada, pendente, desatualizada, divergente, indisponível | Máquina de posição/data freshness/conciliação |
| `idCorrelacao`, `idSolicitacao`, `idOperacao` | Rastreabilidade ponta a ponta | Headers e modelo de estado |
| Eventos de transição com data/hora | Trilha reconstruível para suporte e auditoria | Registro por transição da US2 |
| Código semântico e tempo entre estados | Diagnóstico e métrica de jornada | Taxonomia da US5 + instrumentação |

#### Erros semânticos

| HTTP e código | Quando | Próximo passo |
| --- | --- | --- |
| 503 `SERVICO_INDISPONIVEL` | Origem sem dado servível | Degradar com transparência e retry seguro |
| 429 `MUITAS_REQUISICOES` | Rate limit em pico | Backoff; proteger leitura sem servir dado velho escondido |
| Divergência interna (sem código ao cooperado) | Conciliação falhou | Estado divergente, alerta e runbook; cooperado vê estado, não número errado |

#### Observabilidade

Idade média/máxima do dado servido, latência/erro/saturação por endpoint e horário, divergências por tipo e tempo de correção, cache hit/miss e invalidação, tempo entre estados, contato/reclamação por tema e guardrails do piloto.

#### Matriz critério → teste

| Critérios | Tipo de teste | Evidência esperada |
| --- | --- | --- |
| `CA-US7-01` e `CA-US7-03` | Integração de cache/evento, cache frio e quente | Pendente visível e invalidação após cada evento. |
| `CA-US7-02` e `CA-US7-06` | Contrato de data freshness + degradação | Data-base/idade/estado e alerta no limite `P03`. |
| `CA-US7-04` a `CA-US7-05` | Conciliação com divergência injetada e reprocessamento | Estado divergente, alerta, correção rastreável, sem duplicar. |
| `CA-US7-07` | Segurança/auditoria de suporte | Mesma linha do tempo, acesso mínimo e auditado. |
| `CA-US7-08` | Homologação operacional do piloto | Painéis e critério de pausa/reversão exercitados. |
| Carga em pico | Teste de carga com degradação transparente | Latência `P04` ou degradação nomeada, sem dado velho disfarçado. |

#### Definition of Done (DoD) da US7

- [ ] Critérios `CA-US7-01` a `CA-US7-08` verdes, incluindo divergência injetada, reprocessamento e carga em pico.
- [ ] Painéis de idade do dado, latência, erro, saturação, divergência e tempo entre estados operando com alertas e responsáveis.
- [ ] Runbook de divergência, carga atrasada e indisponibilidade publicado e exercitado com operação/suporte.
- [ ] Cache com TTL/invalidação `P02` demonstrado; estado recém-aceito nunca fica escondido em homologação.
- [ ] Guardrails do piloto e critério de pausa/correção/reversão registrados antes da primeira onda.

Além da DoD global da seção [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

#### Riscos

- Cache melhorar latência e piorar a data freshness — data-base, TTL, invalidação e métrica de idade juntos.
- Prometer transparência e entregar número inconsistente — qualidade de dado, cálculo e conciliação são parte central, não detalhe posterior.
- Regras e qualidade variarem por cooperativa — parametrização e piloto com singulares diferentes.

## Contrato comum da API — princípios, convenções e erros

Base `/api/v2`, preservando os recursos das APIs do case sem renomear (exceto o cancelamento, que passa a ser da solicitação e exige ação do consumidor): evolução versionada, sem quebrar canais existentes de surpresa. Nomes e campos são proposta evolutiva a validar com arquitetura, segurança, compliance e donos do core antes de virar contrato definitivo.

### Princípios

- **Estado sempre consultável:** aplicação, resgate e cancelamento têm identificador e linha do tempo.
- **Número com contexto:** valor com moeda, data-base e natureza — bruto, líquido estimado ou efetivado.
- **Erro acionável:** código estável, mensagem, retry e próximo passo.
- **Idempotência:** repetir solicitação não duplica movimentação; mesma chave e payload devolvem a mesma solicitação, payload diferente retorna conflito.
- **Autorização forte:** cooperado só acessa conta/operação própria ou autorizada, sem confirmar existência de dado alheio. A identidade do cooperado é validada contra o contexto autenticado — `idCliente`, `numCooperativa` e `numConta` do corpo ou do path que divergirem do contexto retornam 403 `SEM_PERMISSAO`, sem vazar dado. Cancelamento é escrita: exige o escopo de escrita da operação (`investimentos_aplicacao` ou `investimentos_resgate`, conforme o tipo), nunca apenas `investimentos_consulta`.
- **Envelope único:** toda resposta, de sucesso ou erro, usa `{mensagens, resultado}` — `resultado` traz os campos da US no sucesso e `null` no erro; `mensagens[]` traz código, mensagem e próximo passo acionável.
- **Data freshness explícita:** cache e posição informam data-base/idade; estado recém-aceito nunca fica escondido.
- **Observabilidade:** correlação ponta a ponta entre canal, API, core, liquidação e suporte.

### Headers, autenticação e convenções

| Item | Uso |
| --- | --- |
| `Authorization: Bearer <token>` + `client_id` | OAuth2 `client_credentials`, com mTLS/certificado ICP-Brasil conforme perfil como premissa a validar com segurança/arquitetura; escopos `investimentos_consulta` (leitura), `investimentos_aplicacao` e `investimentos_resgate` (escrita, incluindo cancelamento da respectiva operação). O token identifica a aplicação; a identidade do cooperado vem do contexto autenticado do canal e é conferida contra `idCliente`/`numCooperativa`/`numConta` — divergência: 403 `SEM_PERMISSAO` |
| `X-Correlation-Id` | Correlação entre canal, API, core, liquidação e suporte |
| `Idempotency-Key` | Obrigatório em POST de aplicação, resgate e cancelamento |
| `Accept-Language: pt-BR` | Mensagens localizadas, sem mudar códigos |
| `If-None-Match` / `ETag` | Cache condicional em consultas, quando aplicável; tratar 429 com backoff e idempotência |
| Envelope | Único em sucesso e erro: `{mensagens, resultado}`. Sucesso: campos das US dentro de `resultado`. Erro: `resultado: null` e `mensagens[]` com código, mensagem e próximo passo (exceção: `409 SOLICITACAO_JA_LIQUIDADA` traz o estado final em `resultado`) |
| Convenções | Datas ISO 8601; valores monetários decimais com `moeda: BRL`; percentuais decimais; IDs opacos; listas com paginação por cursor conforme `P05` (padrão 50, máximo 100) |

### Envelope de erro — exemplo

```json
{
  "mensagens": [{
    "codigo": "PRODUTO_EM_CARENCIA",
    "mensagem": "Este investimento ainda está em carência.",
    "podeTentarNovamente": false,
    "proximoPasso": "AGUARDAR_DATA_LIBERACAO",
    "dataLiberacao": "2027-01-06",
    "idCorrelacao": "corr_01J123"
  }],
  "resultado": null
}
```

### Taxonomia mínima de erros

| HTTP | Códigos | Uso |
| --- | --- | --- |
| 400 | `VALOR_INVALIDO`, `PRODUTO_INVALIDO` | Pedido malformado ou inválido |
| 401 | `NAO_AUTENTICADO` | Sessão/token inválido |
| 403 | `SEM_PERMISSAO` | Conta/operação não autorizada ou identidade divergente do contexto autenticado; cancelamento sem escopo de escrita |
| 404 | `RECURSO_NAO_ENCONTRADO` | Não existe ou não pode ser revelada |
| 409 | `PRODUTO_EM_CARENCIA`, `FORA_DA_JANELA`, `ESTADO_INCOMPATIVEL`, `CHAVE_IDEMPOTENCIA_REUTILIZADA` | Regra/estado impede agora |
| 422 | `SALDO_INSUFICIENTE`, `ABAIXO_DO_MINIMO`, `LIMITE_EXCEDIDO` | Regra de negócio não atendida |
| 429 | `MUITAS_REQUISICOES` | Rate limit |
| 503 | `SERVICO_INDISPONIVEL` | Falha temporária com retry seguro |

### De-para com as APIs do case

| API do case | Rota proposta /api/v2 | Mudança |
| --- | --- | --- |
| `GET /api/v1/operacoes/{{idOperacao}}/detalhes` | `GET /api/v2/operacoes/{{idOperacao}}/detalhes` | Detalhe completo: líquido, impostos, vencimento, carência, estado e elegibilidade |
| Posição da conta (v1) | `GET /api/v2/cooperativas/{{numCooperativa}}/contas/{{numConta}}/posicao` | Consolidada e por aplicação, com data-base e pendentes |
| Movimentações por operação (v1) | `GET /api/v2/cooperativas/{{numCooperativa}}/contas/{{numConta}}/movimentacoes` | Histórico consolidado com filtro e paginação |
| Aplicação em título | `POST /api/v2/titulos/aplicar` | Solicitação acompanhável, idempotência e estado |
| `POST /api/v1/titulos/resgatar` | `POST /api/v2/titulos/resgatar` | Resgate por aplicação, pré-validação e estado |
| Títulos disponíveis (v1) | `POST /api/v2/titulos/disponiveis` com corpo `{idCliente, numCooperativa, numConta}` | Carência, liquidez, tributação, custos, garantia e elegibilidade no contexto do cliente |
| Cancelamento de operação (v1) | `POST /api/v2/solicitacoes/{{idSolicitacao}}/cancelamento` | Passa a ser da solicitação (o `idSolicitacao` nasce no aceite); escopo de escrita; só antes da liquidação (`podeCancelar`/`prazoCancelamento`) |
| Extrato anual/mensal por e-mail | Sem equivalente na v2 neste trimestre — permanece na v1 | Não é substituído pela consulta online de movimentações; a depreciação da v1 não alcança o extrato enquanto não houver equivalente |
| Posição do cliente (v1, por cliente) | Sem equivalente direto na v2 neste trimestre — permanece na v1 | A v2 expõe posição por cooperativa/conta; a visão por cliente fica fora da depreciação até haver equivalente |

Rotas novas de suporte à jornada: `titulos/aplicar/pre-validacao`, `titulos/resgatar/pre-validacao`, `solicitacoes/{idSolicitacao}/linha-do-tempo` e `solicitacoes/{idSolicitacao}`. Método e corpo de `titulos/disponiveis` decididos em `P15`: `POST` com `{idCliente, numCooperativa, numConta}`, preservando o recurso do case.

### Impactos positivos e regulatórios

| Impacto | Como aparece / mitigação |
| --- | --- |
| Menos invisibilidade e bloqueio percebido | Pendente visível antes da posição final; carência, janela e erro com motivo e próximo passo |
| Transparência e conduta | Custo, imposto, carência, liquidez, garantia e líquido visíveis antes e depois; comparação separada de recomendação personalizada |
| Reclamação e auditoria | Linha do tempo e correlação sustentam resposta conclusiva; estado e conciliação criam trilha reconstruível |
| Risco: líquido/pendente lidos como garantido/liquidado | Rótulo de estimativa, premissa, data-base, estados nomeados e teste de compreensão |
| Risco: garantia superprometida ou dado exposto | Tipo, limite e elegibilidade do FGCoop juntos; autorização, minimização e testes de acesso |
| Risco: cálculo errado ou cache velho | Dono do cálculo, exemplos conferíveis, conciliação, TTL, invalidação e métrica de idade |

## Dependências, validação, DoR e DoD

- **US1, US2 e US3** dependem de o core/liquidação expor estado e eventos, e de `POSICAO`/`MOVIMENTO` terem qualidade, cálculo e data-base confiáveis.
- **US4 e US5** dependem da taxonomia de erros e das regras de elegibilidade do core por produto/cooperativa; pré-validação cobre parte, não tudo.
- **US6** depende de conteúdo de produto validado: garantia, custo e imposto não são texto livre do canal.
- **US7** é pré-requisito de confiança das demais: sem data freshness e conciliação, posição completa pode exibir número velho com cara de novo.
- **Canais** precisam exibir estado, líquido, datas, elegibilidade e erro na linguagem combinada — API completa sem exibição não gera valor percebido.

### Validação antes de escalar

- Linha de base antes do piloto, por produto, canal, cooperativa e horário: volume, erro por motivo, latência em pico, tempos entre estados, idade do dado, contatos/reclamações, abandono, NPS e captação. Sem linha de base, melhora vira opinião; metas numéricas só depois dela.
- Teste de compreensão (bruto × líquido, carência, vencimento, pendente, erro), revisão de textos com produto/compliance/suporte, conferência de cálculo RDC/LCI/LCA, reconciliação amostral e teste de contrato, estado e carga.
- Piloto controlado em grupo limitado, monitoramento diário de guardrails e expansão por ondas só com guardrails estáveis e jornada melhor; divergência, duplicidade ou reclamação grave pausa, corrige ou reverte.
- Hierarquia de leitura: guardrails primeiro, sucesso da jornada como mecanismo, NPS como resultado percebido, captação e digital como resultados de negócio.

### Definition of Ready (DoR) — checklist de handoff antes de codificar

- Confirmar donos de core, liquidação, cálculo, canais, suporte e compliance.
- Fechar estados e transições, taxonomia de erros e mensagens, fonte da verdade de posição/movimentação/estado/cálculo.
- Definir idempotência, concorrência, retry, autorização por cooperado/conta/cooperativa/operação.
- Fechar os parâmetros `P01`–`P17` aplicáveis ou registrar TBD bloqueante com dono e data; US com TBD bloqueante aberto não entra em sprint (exceção: `P17` bloqueia só a exibição da alíquota nova, não o núcleo de US1, US4 e US6).
- Definir observabilidade, alertas, runbook e testes de contrato, estado, cálculo, conciliação, carga e acesso indevido.

**Definition of Done (DoD):** uma história está done quando a DoD global e a DoD específica da US estão cumpridas com evidência — critérios `CA-USn-nn` verdes, contrato e erros no Swagger/collection, canal exibindo estado e data-base na linguagem combinada com acessibilidade, instrumentação emitida e suporte diagnosticando pelo ID de correlação. Ver [Padrão de escrita, DoR e DoD](#padrão-de-escrita-das-us-dor-e-dod).

## Conclusão

**E1 mostra e acompanha, E2 movimenta sem tentativa e erro, E3 sustenta decisão e confiança no dado.** Com os 3 épicos e as 7 histórias detalhados — padrão de escrita, DoR e DoD por épico e por US, critérios numerados em Dado/Quando/Então, exemplos de borda, parâmetros com dono, matriz critério → teste, regras, fluxos, máquinas de estado, contrato, campos, erros, observabilidade e riscos — o handoff está completo sem dividir em tarefas pequenas demais. Sete histórias bastam para o trade-off da etapa seguinte decidir o que entra no trimestre, o que é componente de demanda já planejada e o que fica no backlog.
