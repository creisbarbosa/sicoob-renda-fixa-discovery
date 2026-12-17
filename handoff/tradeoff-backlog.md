# Trade-off do backlog — Renda Fixa

> **Antes de ler:** Este documento mostra o que entra, o que sai e o que vai para o backlog, e por quê. "Trade-off" significa escolher uma coisa abrindo mão de outra. Nenhum número de prazo ou meta foi inventado: o que depende de confirmação está marcado. Termos no [glossário](../entrega/glossario.md).

## Sumário

- [1. Decisão executiva](#1-decisão-executiva)
- [2. Premissas e capacidade](#2-premissas-e-capacidade)
- [3. TBDs do trimestre](#3-tbds-do-trimestre)
- [4. Critérios de decisão em ordem de prioridade](#4-critérios-de-decisão-em-ordem-de-prioridade)
- [5. De-para: demanda × US × decisão](#5-de-para-demanda--us--decisão)
- [6. O que entra, o que é reorganizado e o que fica fora](#6-o-que-entra-o-que-é-reorganizado-e-o-que-fica-fora)
- [7. Ordenação em ondas 0–3](#7-ordenação-em-ondas-03)
- [8. Dependências e caminho crítico](#8-dependências-e-caminho-crítico)
- [9. Custo de oportunidade](#9-custo-de-oportunidade)
- [10. Riscos do trade-off](#10-riscos-do-trade-off)
- [11. Cenários de atraso: auditoria, D0, cache e eventos do core](#11-cenários-de-atraso-auditoria-d0-cache-e-eventos-do-core)
- [12. Gatilhos para expandir, pausar ou reverter](#12-gatilhos-para-expandir-pausar-ou-reverter)
- [13. Comunicação para cooperativas, suporte e consumidores da API](#13-comunicação-para-cooperativas-suporte-e-consumidores-da-api)
- [14. DoR e DoD do trimestre](#14-dor-e-dod-do-trimestre)
- [15. Conclusão](#15-conclusão)

---

## 1. Decisão executiva

**Não somar escopo a um trimestre já cheio.**

O planejamento trimestral já contém seis demandas que, estimadas, consumiriam todo o trimestre. Não há capacidade ociosa para simplesmente acrescentar a solução priorizada por cima delas. A decisão, portanto, não é “fazer tudo”, e sim **reorganizar as demandas existentes como componentes de uma única capacidade** — a posição confiável e acompanhável de renda fixa — protegendo o que não pode ser tratado como opcional e adiando explicitamente o que compete pela mesma capacidade sem atacar o problema raiz.

A decisão central tem quatro partes:

1. **Reorganizar, não somar.** Performance de aplicação/resgate, histórico, D0 e cache deixam de ser entregas isoladas e passam a ser componentes da posição confiável e acompanhável (E1, E2 e E3; US1–US7).
2. **Proteger o guardrail.** O controle de margem de renda variável, ponto de auditoria externa, fica protegido como guardrail de conformidade. Ele não entra na disputa por valor de jornada e não é adiado para financiar escopo novo sem discussão formal de risco, prazo e consequência.
3. **Adiar o que depende da base.** Simulador completo, prateleira nova (Tesouro Direto, LF, novos fundos), recomendação personalizada, automações, redução do valor mínimo e redesenho integral do canal ficam fora do trimestre. Eles dependem de dado, cálculo e estado confiáveis — ou competem com a correção da jornada atual.
4. **Entregar por ondas com critério de parada.** A ordenação em ondas 0–3, com caminho crítico, cenários de atraso e gatilhos de expandir, pausar ou reverter, evita que atraso em um componente vire promessa quebrada no canal.

**Escopo mínimo da capacidade:** estado acompanhável da solicitação + posição completa com data-base + erro semântico. Se a capacidade real (`T02`) só comportar metade do plano, é o núcleo que fica — D0, cache amplo, comparação enriquecida e histórico refinado são incrementos condicionados, cortados antes dele (ordem de corte na seção 8.2).

> Em uma frase: o trimestre troca seis entregas separadas por uma capacidade unificadora — o cooperado confirmar, entender, acompanhar e movimentar o investimento com informação suficiente, atualizada e confiável — sem sacrificar o ponto de auditoria.

### 1.1 Por que não manter as seis demandas como estão

Manter performance, histórico, D0, auditoria, simulador e cache como entregas separadas preserva o plano, mas não garante a jornada:

- cache antes de D0 pode acelerar a entrega de dado desatualizado;
- D0 sem estado da operação não elimina janelas de liquidação, fins de semana, feriados, rejeições e falhas;
- simulador antes de líquido, carência e regra tributária bem definidos pode simular errado e aumentar a sensação de engano;
- histórico sem conciliação pode exibir movimentação que não fecha com a posição;
- performance sem erro semântico continua bloqueando o cooperado, só que mais rápido.

O problema não é ausência de iniciativas. É a combinação e a ordem. Sem uma capacidade unificadora de posição e estado, cada demanda pode ser entregue e, ainda assim, o cooperado continuar sem saber onde está o dinheiro, quanto tem líquido, quando pode resgatar e por que uma operação falhou.

### 1.2 O que esta etapa decide — e o que não decide

| Decide | Não decide |
|---|---|
| O que entra, o que é reorganizado e o que fica fora do trimestre | Estimativas absolutas de esforço, pontos ou prazo por item (tamanhos relativos P/M/G estão na seção 2.4) |
| A ordem em ondas e o caminho crítico | A quebra das US em tasks — isso é do TL com o time |
| O destino do ponto de auditoria externa | SLA vigente de latência, data freshness ou disponibilidade |
| Custo de oportunidade, riscos e cenários de atraso | Regra nova de carência, liquidação ou valor mínimo |
| Gatilhos de expandir, pausar ou reverter | Lançamento de produto novo ou recomendação personalizada |
| DoR e DoD do trimestre | Metas numéricas finais antes da linha de base |

---

## 2. Premissas e capacidade

### 2.1 Premissas do case

| # | Premissa | Implicação para o trade-off |
|---|---|---|
| P-1 | O backlog planejado já consome todo o trimestre | Toda inclusão exige reorganização, redução ou adiamento explícito |
| P-2 | Metas simultâneas: NPS 90, captação de renda fixa +10% e canais digitais +25% | Nenhuma meta pode ser perseguida destruindo outra; confiança é o mecanismo comum |
| P-3 | O grupo de causas de informação de produto, exposição de dado e data freshness/estado reúne 13/26 feedbacks (10/26 sem os itens mais contestáveis; conclusão corroborada tecnicamente); a etapa mais recorrente é acompanhar (9/26) | Acompanhar vem antes de ampliar prateleira ou simular |
| P-4 | Liquidação informada até as 17h; cancelamento entre 00:00 e 17:59; carga de saldo atual em D1. Premissa: cancelamento só desfaz solicitação ainda não liquidada — liquidou, o caminho é resgate conforme elegibilidade | Estado e previsão são obrigatórios mesmo com D0; `podeCancelar`/`prazoCancelamento` refletem a premissa |
| P-5 | Valor mínimo de R$ 1.000 nos exemplos de títulos disponíveis | Redução de mínimo é decisão de produto/funding, não atalho de captação |
| P-6 | Baixa performance em endpoints e indisponibilidade em pico | Performance entra, mas subordinada a data freshness e correção do dado |
| P-7 | Erros de aplicação e resgate são comunicados de forma genérica | Erro semântico é parte da solução, não polimento posterior |
| P-8 | Já houve reclamação no BACEN por invisibilidade no dia da aplicação | Invisibilidade é risco de conduta e confiança, não só UX |

### 2.2 Capacidade em faixas relativas

Os materiais do case não trazem estimativas fechadas por demanda. Inventar número de sprints, pontos ou prazo seria precisão enganosa. A única escala de tempo do documento é o roadmap de 13 semanas (diagrama 2a, seção 7): os sprints de duas semanas e a escala S1 a S13 são **premissa ilustrativa**, a confirmar em `T02` (dono: produto, líder técnico e gestão de capacidade), usada só para mostrar ordem e sobreposição entre os itens, não como prazo nem estimativa. A capacidade é tratada em **faixas relativas**, a serem confirmadas no refinamento com o time (ver TBDs):

| Faixa | Leitura | Uso nesta decisão |
|---|---|---|
| **Protegida** | Não disputa capacidade com escopo de jornada | Ponto de auditoria externa |
| **Alta** | Consome parcela relevante do trimestre e tem dependência externa ou de core/dados | D0, estado/posição, conciliação |
| **Média** | Entregável dentro do trimestre se a base estiver pronta | Histórico, prévia, erro semântico, comparação |
| **Condicionada** | Só entra se pré-condição de dado/cálculo/performance for provada | Cache amplo, simulador |
| **Fora** | Não cabe sem retirar algo protegido ou do caminho crítico | Prateleira, recomendação, automações, redesenho integral |

Regra de capacidade: **se algo novo entrar, algo nomeado sai ou é reduzido na mesma decisão**. Não existe “encaixar no fim do trimestre” sem dono, sem critério e sem custo de oportunidade registrado.

### 2.3 Reserva para imprevisto

Um trimestre sem folga transforma qualquer atraso em corte silencioso de qualidade — justamente onde o risco é maior: conciliação, teste de borda tributária, acessibilidade e suporte. Por isso:

- a Onda 3 é a primeira candidata a redução, nunca a conciliação nem o guardrail;
- cache amplo e comparação enriquecida são escopo opcional; posição, estado e erro explicável não são;
- piloto e expansão gradual fazem parte do plano, não são tempo “sobrando”.

### 2.4 Tamanhos relativos por US, fatia e onda

Sem estimativa absoluta, pontos ou prazo: **P/M/G é ordem de grandeza relativa** entre itens deste trimestre, para a conta de capacidade ser verificável e para `T02` confirmar ou corrigir no refinamento. G não é “o dobro de M” — é a faixa que exige frente externa (core, dados, liquidação) ou sustenta outras US.

| Item | Tamanho relativo | Por quê |
|---|---|---|
| US1 · Posição completa | **G** | Posição por lote e consolidada, cálculo de líquido/impostos, data-base e pendente separado |
| US2 · Estado e linha do tempo | **G** | Eventos do core/liquidação, máquina de estados, idempotência e concorrência cancelamento × liquidação |
| US3 · Histórico consolidado | **M** | Consolida e pagina sobre eventos/posição que US1/US2 já expõem; conciliação é o custo real |
| US4 · Prévia antes de confirmar | **M** | Pré-validação e revalidação reusando regra/cálculo; sem simulador livre |
| US5 · Erro com motivo | **M** | Taxonomia, envelope único e mensagens aprovadas; custo maior é inventário de motivos do core |
| US6 · Comparar RDC/LCI/LCA | **M** (essencial **P**) | Catálogo e regra do produto; enriquecimentos além do essencial são escopo opcional |
| US7 · Data freshness e conciliação | **G** | Data freshness (há quanto tempo o dado foi atualizado; métrica: idade/defasagem do dado, data age/lag), conciliação, cache condicionado, observabilidade e suporte ao piloto |
| Fatia do escopo mínimo (estado + posição com data-base + erro semântico) | **G** | É o mínimo que resolve invisibilidade e bloqueio sem motivo; não é cortável |
| D0 (componente) | **G** | Janela, origem, reprocessamento e horário de conclusão (`T03`) |
| Performance de aplicação/resgate | **M** | Diagnóstico de pico (`T04`) + aceite com estado/erro; sem reescrever o core |
| Cache pontual seguro / cache amplo | **P** / **M** condicionado | Pontual com TTL e invalidação provados; amplo só depois de data freshness provada |
| Canal (IB/mobile) | **M** | Exibir estado, líquido, datas e erro com acessibilidade nas telas da jornada |
| Suporte e comunicação | **P** | Roteiro, mesma linha do tempo e escalação; cresce se virar ferramenta nova |
| Compliance (textos, conduta, garantia) | **P**–**M** | Aprovação de textos e fronteira comparação × recomendação; vira M se exigir parecer novo |
| Auditoria externa (protegida) | **TBD** (`T01`) | Tamanho e prazo fora da disputa até `T01` fechar |

| Onda | Conteúdo | Tamanho relativo da onda |
|---|---|---|
| 0 · Proteger e medir | Auditoria encaminhada, linha de base, taxonomia, regras em fechamento | **M** (auditoria à parte, protegida) |
| 1 · Visível e acompanhável | US2, US1, US7 mínima, D0 como componente (só se `T03` provar) | **G** — a onda mais pesada; é o núcleo |
| 2 · Movimentar sem tentativa e erro | US5, US4, US3, performance, cache condicionado | **G** |
| 3 · Decidir, pilotar e expandir | US6 completa, piloto, expansão gradual | **M** — primeira candidata a redução |

Leitura da conta: duas ondas G (1 e 2) só cabem porque simulador completo, cache amplo e prateleira saem do trimestre (seção 2.5) e porque histórico, prévia e erro reusam a base de estado/posição em vez de serem sistemas separados. Se `T02` mostrar capacidade menor que essa ordem de grandeza, corta-se na ordem da seção 8.2 — nunca o núcleo nem a auditoria.

### 2.5 O que os adiamentos liberam — a conta explícita

Adiar não cria folga: libera capacidade nomeada, realocada para o núcleo e para as frentes que as seis demandas originais não cobriam (estado, pré-validação, conciliação, instrumentação, canal e suporte).

| Adiado / reduzido | Tamanho relativo liberado | O que financia |
|---|---|---|
| Simulador completo (fica a prévia da operação real, US4, e a comparação essencial, US6) | **G** | US4 (M) + US6 essencial (P) e a validação de cálculo que o simulador exigiria sem base |
| Cache amplo de consulta (fica cache pontual seguro) | **M** | Invalidação por evento, data-base/idade do dado e observabilidade da US7 — cache sem mascarar dado velho |
| Prateleira nova: Tesouro Direto, LF e novos fundos | **G** (cada produto novo tenderia a G próprio) | US2 estado acompanhável e US1 posição completa — o núcleo que a prateleira nova também exigiria |
| Recomendação personalizada | **G** | Suitability não entra; comparação informativa (US6) cobre a decisão sem risco de conduta |
| Automações e resgate automático | **M** | Concorrência, idempotência e reversão seguras das movimentações atuais |
| Redesenho integral do canal | **G** | Adoção focada nas telas da jornada (canal M), sobre dado e estado confiáveis |
| Redução do valor mínimo | **M** | Nada neste trimestre: sem evidência de ticket/funding, o esforço iria para aposta, não para a dor |

Em ordem de grandeza relativa, simulador completo (G) + cache amplo (M) + prateleira (G) liberam o equivalente às frentes novas que a reorganização acrescenta — estado/linha do tempo, pré-validação, conciliação e instrumentação. Em tese, é essa troca, e não capacidade ociosa, que faz “reorganizar, não somar” fechar, mas isso é hipótese (seção 2.14): os tamanhos são relativos e `T02` os confirma ou refuta; se divergirem, a ordem de corte da seção 8.2 decide o que sai.

### 2.6 Donos nomeados por frente

Componente sem dono não entra na conta. Cada frente tem área dona, entrega esperada e onda — o nome da pessoa é do refinamento, a responsabilidade não é opcional.

| Frente | Dono (área) | Entrega no trimestre | Onda |
|---|---|---|---|
| D0 / carga de saldo | Dados + operação, com core/liquidação | Janela, reprocessamento e horário de conclusão provados (`T03`); sem promessa antes disso | 1 |
| Performance | Arquitetura + SRE (back-end de investimentos) | Diagnóstico de pico (`T04`), aceite e leitura dentro de `P04`, teste de carga | 2 |
| Cache | Arquitetura + dados | TTL, invalidação por evento e data-base/idade do dado; cache amplo só condicionado | 2 |
| Data freshness e conciliação (US7) | Dados + operação, com suporte | Idade/defasagem do dado medida, divergência detectável, alertas e runbook | 1–3 |
| Canal digital | Canais (internet banking e mobile) + UX | Estado, líquido, datas, elegibilidade e erro exibidos com acessibilidade | 1–3 |
| Suporte e cooperativas | Suporte/atendimento + relacionamento com cooperativas | Roteiro por tema, mesma linha do tempo do cooperado, escalação por correlação | 0–3 |
| Compliance e conduta | Compliance, com jurídico/tributário | Textos de risco/custo/garantia, fronteira comparação × recomendação, ponto de auditoria (`T01`) | 0–3 |
| Cálculo e regras de produto | Produto + cálculo | Líquido, IR/IOF, carência e elegibilidade com fonte (`T06`) e exemplos conferíveis | 0–2 |
| Qualidade | QA + TL | Matriz critério → teste, massa de borda, concorrência e carga | 0–3 |

---

### 2.7 Origem dos dados: o que já existe e o que é construção nova

A [matriz de origem dos dados](../api/documentacao-tecnica-api.md#9-origem-dos-dados-e-faseamento) separa o contrato em dado que já existe em `POSICAO`/`MOVIMENTO`, derivado por regra, fonte externa e persistência nova. Isso muda a leitura da capacidade sem mudar os tamanhos relativos da seção 2.4:

- **Exposição primeiro:** posição completa (US1), histórico (US3) e erro semântico na borda saem, em essência, de dado existente mais regra — por isso abrem a Onda 1 mesmo se a data-base ainda for D1, desde que exibida.
- **Frente nova pesada:** solicitação/estado/eventos, idempotência e conciliação não existem nas tabelas do case (`POSICAO` é foto pós-liquidação; `MOVIMENTO`, filme do realizado). É construção nova com dependência do core/liquidação, e é o que justifica US2, US7 e D0 como **G**.
- **Fonte externa não é detalhe:** catálogo governado (US6), saldo/limites (US4) e textos de garantia/risco precisam de dono e vigência; sem fonte, o campo não entra e a US correspondente não é promovida além do essencial.

Faseamento dentro das ondas: Onda 0 fecha regras, taxonomia, donos de fonte e o gatilho do Plano B de estado; Onda 1 entrega exposição do existente e a frente de estado em paralelo; Ondas 2–3 colocam prévia completa, cache condicionado e comparação sobre essa base. Nenhuma onda promete estado fino ou tempo real que a origem do dado ainda não sustenta.

### 2.8 Estratégia de execução: o projeto dentro de um trimestre com outras entregas

O trimestre não é só deste projeto. Além das seis demandas reorganizadas, o time convive com sustentação da operação atual, dependências de outros times e imprevistos. A estratégia abaixo protege o núcleo sem fingir que o restante não existe. Percentuais são **premissa de planejamento** para tornar a conta discutível — a confirmar ou corrigir em `T02` com a capacidade real por frente; não são estimativa de esforço.

| Faixa da capacidade do time | Premissa | O que cobre | Regra |
|---|---:|---|---|
| Guardrail/auditoria externa | Fora da conta, protegida | Controle de margem de renda variável e evidências | Não financia escopo; tamanho e prazo fecham em `T01` |
| Núcleo + demandas reorganizadas | ~60% | US1–US7 nas ondas, D0 como componente (só se `T03` provar), performance e cache condicionado | É a entrega do trimestre; corte só na ordem da seção 8.2 |
| Sustentação e operação | ~15% | Incidentes, correções, suporte à produção atual e às cooperativas | Reserva explícita: sem ela, sustentação rouba o núcleo em silêncio |
| Integração e homologação de consumidores | ~10% | Canais IB/mobile homologando a v2, contract tests, office hours, suporte à migração | Consumidor sem capacidade de homologar atrasa o go-live tanto quanto back-end atrasado |
| Reserva para imprevisto e dependência externa | ~15% | Atraso de core/dados/canais, retrabalho de regra, cenário de capacidade reduzida da seção 2.13 | Se não for usada, acelera escopo opcional da Onda 3 — nunca vira escopo novo por inércia |

Por que reservar sustentação e dependência: a operação atual continua gerando incidente e dúvida de cooperado durante o trimestre, e as frentes mais pesadas (estado/eventos, D0, catálogo, canais) dependem de times que também têm outros compromissos. Planejar 100% de alocação no projeto é planejar o atraso sem dono. A reserva é o que transforma atraso de dependência em reordenação, e não em corte silencioso de conciliação, teste de borda ou acessibilidade.

Leitura por onda: a Onda 0 consome principalmente produto, cálculo, compliance e dados (fechar regras e linha de base); as Ondas 1–2 concentram back-end, core/liquidação e canais; a Onda 3 desloca peso para piloto, suporte, cooperativas e leitura de resultado. A faixa de sustentação não some em nenhuma onda.

### 2.9 Priorização para o time: regra de entrada e WIP

- **Regra de entrada:** demanda nova só entra no trimestre se passar pelos critérios em ordem de prioridade da seção 4 **e** nomear o que sai ou é reduzido na mesma decisão, com dono e custo de oportunidade registrados. “Encaixar” sem troca não é decisão, é dívida escondida.
- **O que pode furar a fila:** risco regulatório/auditoria, divergência financeira, indisponibilidade em pico e defeito que bloqueie a jornada já entregue. Furar a fila consome a reserva de imprevisto primeiro; se ela acabar, corta-se escopo opcional na ordem da seção 8.2.
- **O que não pode furar a fila:** pedido comercial sem guardrail, prateleira nova, simulador completo e redesenho de canal — todos já têm condição de reentrada registrada e voltam pelo próximo ciclo, não por urgência declarada.
- **WIP limit (premissa a confirmar com o TL):** uma onda ativa por frente e, por time, no máximo duas US em construção ao mesmo tempo — uma do caminho crítico e uma de sustentação da base. US nova só começa quando a anterior atinge DoD ou é pausada formalmente no checkpoint. O limite existe para o trimestre terminar coisas, não para começar tudo.
- **Fila visível:** o que espera fica nomeado com condição de reentrada; item sem dono, sem critério ou sem onda não está na fila, está no ruído.

### 2.10 Sequência entre times: quem destrava quem

| Time/frente | Entrega que destrava | Quem depende | Marco de sincronização |
|---|---|---|---|
| Produto + cálculo + compliance | Regras de produto, tributação e textos (`T06`) | US1, US4, US5, US6 e canais | DoR da Onda 1: nenhum número sem fonte |
| Core/liquidação | Eventos de solicitação ou decisão do Plano B; janela e calendário | US2, cancelamento, previsão | Gatilho do fallback decidido na DoR da Onda 1 (seção 11.5) |
| Dados + operação | `POSICAO`/`MOVIMENTO` confiáveis, D0 (se `T03` provar), conciliação, idade do dado | US1, US3, US7 | Checkpoint da Onda 1: divergência detectável |
| Back-end de investimentos | Contrato v2, estado, erro semântico, idempotência | Canais, suporte, QA | Abertura da homologação por onda |
| Canais IB/mobile + UX | Telas de estado, líquido, datas e erro com acessibilidade | Piloto e adoção | Aceite de homologação do consumidor antes do go-live |
| QA + TL | Contract tests, massa de borda, concorrência e carga | Go/no-go de cada onda | Checkpoint de onda com evidência, não opinião |
| Suporte + cooperativas | Roteiro, linguagem única e escalação por correlação | Piloto e expansão | Roteiro pronto antes do piloto, não depois da primeira reclamação |

Checkpoint por onda, com decisão **go/no-go registrada**: go exige critério de saída da onda atendido, guardrails estáveis, homologação dos consumidores da onda aceita e suporte preparado; no-go não é fracasso, é a decisão de não prometer o que ainda não está provado — a onda seguinte não abre homologação sobre base reprovada.

### 2.11 Convivência com as outras frentes do trimestre

- **Roda em paralelo sem disputar as mesmas pessoas:** auditoria externa (capacidade reservada, dono próprio), preparação de conteúdo/regra da US6 desde a Onda 0, roteiro de suporte e comunicação aos consumidores — trabalho de produto, compliance e suporte que não consome back-end.
- **Disputa as mesmas pessoas e precisa de arbitragem:** core/liquidação (eventos × outras demandas do core), dados (D0 × outras cargas), canais (jornada de renda fixa × outras jornadas) e QA (homologação da v2 × regressão do restante). A arbitragem usa os critérios em ordem de prioridade e é registrada no checkpoint; quem perde a disputa recebe novo horizonte nomeado, não silêncio.
- **Proteção contra troca de contexto:** uma onda ativa por frente, WIP limit da seção 2.9 e checkpoint como único momento de reordenação — prioridade não muda no meio da onda por conversa de corredor.
- **Proteção contra “só mais uma demanda”:** regra de entrada da seção 2.9. Toda inclusão mostra a troca; toda troca atualiza custo de oportunidade e comunicação aos afetados.

### 2.12 Governança leve

| Ritual/decisão | Cadência (premissa) | Dono | Saída registrada |
|---|---|---|---|
| Refinamento das US da próxima onda | Semanal | Produto + TL | DoR verificada, TBDs com dono e data, fatiamento combinado |
| Checkpoint de onda (go/no-go) | Fim de cada onda | Produto, com TL, operação e compliance | Decisão de go/no-go da GMUD da onda: liberar, pausar ou reverter, com evidência de guardrail, jornada, homologação dos consumidores e rollback ensaiado |
| Revisão de guardrails e métricas | Quinzenal e no pós-go-live | Produto + dados + suporte | Leitura de divergência, erro por código, idade do dado, contato e reclamação |
| Mudança de prioridade | Sob demanda, só no checkpoint salvo furar-fila da seção 2.9 | Produto, com gestão de capacidade | O que entra, o que sai, quem é afetado e como foi comunicado |

Mudança de prioridade sem registro não vale: o registro é curto — decisão, critério de prioridade usado, troca feita e comunicação enviada — e fica junto do trade-off, para o trimestre ser auditável sem burocracia. Mudança que chega a produção passa pela GMUD da onda (processo em [`comunicacao-e-migracao-api.md`](../api/comunicacao-e-migracao-api.md)): o checkpoint é a aprovação/go-no-go dessa GMUD, e o comunicado técnico aos consumidores referencia o número dela. Prioridade urgente que fura fila pela seção 2.9 segue a trilha emergencial da GMUD — aprovação curta registrada e revisão pós-mudança — sem furar o processo em silêncio.

### 2.13 Cenário de capacidade reduzida: outra frente urgente entra no trimestre

Se uma frente urgente e legítima entrar — regulatória, de risco ou de indisponibilidade — a resposta já está decidida:

1. Consome primeiro a reserva de imprevisto (~15%).
2. Pausa, nesta ordem: enriquecimentos da US6, cache amplo, refinamentos de histórico e expansão do piloto (ordem de corte da seção 8.2).
3. Reduz o piloto ao menor tamanho que ainda prova guardrail e jornada, em vez de cancelar a prova.
4. **Nunca pausa:** auditoria protegida, escopo mínimo (estado acompanhável, posição completa com data-base, erro semântico), conciliação e suporte ao que já está em produção.
5. Retomada: item pausado volta pela condição de reentrada registrada, no checkpoint seguinte, com comunicação a canais, cooperativas e suporte sobre o novo horizonte — pausa sem comunicação vira promessa quebrada.

Se a capacidade reduzida consumir reserva e escopo opcional e ainda assim não couber, a decisão sobe formalmente com risco registrado, como no cenário de auditoria da seção 11.1. O que não acontece é o trimestre absorver tudo cortando qualidade em silêncio.

### 2.14 Balanço líquido das seis demandas e cenários de capacidade

Esta seção responde à pergunta mais dura sobre o trade-off: **o que, de fato, deixou de ser feito?** Ela não substitui as seções 5 a 7; resume o resultado em uma leitura só e diz o que acontece conforme a capacidade real (`T02`).

**Balanço das seis demandas originais**

| # | Demanda original | Entra no trimestre | Deixa de ser feito neste trimestre | Faixa de capacidade |
|---|---|---|---|---|
| 1 | Performance de aplicação e resgate | Diagnóstico de pico (`T04`) mais idempotência, prévia e erro semântico (US4, US5) | Otimização ampla sem causa provada; reescrita do core | Mantida (M) |
| 2 | Histórico de movimentações | Histórico conciliado e paginado (US3) | Refinamentos além do conciliado e paginado | Mantida (M) |
| 3 | Carga D0 | Componente da posição, só se `T03` provar viabilidade, com data-base visível e fallback D1 (US1, US7) | Promessa de "tempo real" e D0 como entrega comercial isolada | Mantida (G), sujeita a `T03` |
| 4 | Margem de renda variável (auditoria) | Protegida | Nada | Protegida |
| 5 | Simulador de investimento | Prévia da operação real (US4) e comparação essencial (US6) | **Simulador livre completo** | **Liberada (G)** |
| 6 | Cache das APIs de consulta | Cache pontual seguro, com TTL e invalidação provados | **Cache amplo** | **Liberada (M)** |

**Leitura honesta do balanço.** Do planejamento original, o que sai de verdade é pouco: o simulador completo e o cache amplo. O que entra e **não existia** nas seis demandas é estado acompanhável (US2, G), posição completa (US1, G), data freshness e conciliação (US7, G) e erro semântico (US5, M). Portanto o trade-off só fecha se uma hipótese for verdadeira: parte do esforço de histórico, D0, performance e simulador é **reaproveitada** por US1, US2 e US7, porque as fontes, a conciliação e as regras de cálculo são as mesmas. Isso é uma hipótese de planejamento, não um fato medido.

**Como a hipótese é refutada:** se `T02` mostrar que US1, US2 e US7 não reaproveitam a base de D0, histórico e cálculo, ou se `T04` mostrar que a causa da lentidão exige reescrita de core, a conta não fecha e vale o cenário C abaixo. Nesse caso não se soma escopo nem se corta qualidade em silêncio: o plano encolhe para o núcleo.

**Cenários de capacidade, decididos na DoR da Onda 1**

| Cenário | Leitura de `T02` | Entrega | Cai, nesta ordem | O que comunicar |
|---|---|---|---|---|
| **A · Cheio** | Capacidade confirma as ondas 0 a 3 | Núcleo, US3, US4, US5, US6 completa, piloto e expansão gradual | Nada | Plano normal |
| **B · Reduzido** | Cobre o núcleo e a maior parte da Onda 2 | Núcleo, US5, US4, US3 conciliado, comparação essencial de títulos (US6 essencial) e piloto reduzido; D0 só se `T03` provar viabilidade (senão fica D1 com data-base explícita) | Enriquecimentos da US6 (fica o essencial), cache amplo, refinamentos de histórico, expansão do piloto | Cooperativas recebem novo horizonte de expansão |
| **C · Mínimo (piso proposto, a aprovar)** | Cobre só o núcleo e a auditoria | Estado acompanhável (US2), posição completa com data-base (US1, com US7 mínima), erro semântico (US5), linha de base e piloto no menor tamanho | Prévia completa (fica pré-validação com motivo), histórico consolidado, comparação, cache e D0 (fica D1 com data-base explícita) | "Primeiro saber onde está o dinheiro"; sem promessa de tempo real nem de novos recursos |

O cenário C corta mais fundo que a ordem de corte da seção 8.2 (que não inclui a prévia completa, o histórico consolidado nem o D0 inteiro); por isso é o piso proposto, a aprovar pelo dono do produto: o corte mínimo proposto, usado só se a capacidade confirmada em `T02` não cobrir o cenário B. Os cenários A e B seguem a 8.2. Em qualquer cenário valem as regras já definidas: a auditoria protegida e o escopo mínimo nunca caem primeiro (seção 8.2), e **entrou algo, sai algo nomeado** (seção 2.2). O que muda entre os cenários é só o ponto de corte, e ele é escolhido antes de a pressão chegar.


---

## 3. TBDs do trimestre

Número sem dono vira promessa inventada. Cada item abaixo depende de outra área ou de uma medição, tem dono e destrava uma parte do plano; a última coluna diz o que já assumimos até lá. Dependência bloqueante precisa fechar na DoR da onda que a usa; os demais parâmetros de produto e API (P01–P17) estão em `epicos-historias.md`.

| ID | O que confirmar | Com quem | O que isso destrava | O que já temos ou assumimos até lá |
|---|---|---|---|---|
| `T01` | Prazo, consequência e evidência exigida da auditoria externa de renda variável | Compliance, auditoria e produto | Onda 0 e qualquer mudança na capacidade reservada | Auditoria protegida: capacidade reservada, fora da disputa |
| `T02` | Capacidade real do trimestre por área e os tamanhos P, M e G | Produto, líder técnico e gestão de capacidade | Fechamento das ondas 1 a 3 | Tamanhos relativos e divisão de capacidade como proposta; sprints e semanas ilustrativos |
| `T03` | Se a carga de saldo no mesmo dia (D0) cabe: janela, origem, reprocessamento e horário de conclusão | Dados, operação e sistema central | D0 na Onda 1 e qualquer promessa de atualização no canal | O roadmap trata D0 como condicional; o saldo fica no dia seguinte, com data-base explícita; nada é prometido como tempo real |
| `T04` | Causa da lentidão em horário de pico e onde o cache ajuda sem esconder dado velho | Arquitetura e confiabilidade | Onda 2 e o tamanho do cache | Só cache pontual, com validade limitada e data-base visível; cache amplo fica no backlog |
| `T05` | Medir como está hoje (erros por motivo, tempo de resposta em pico, idade do dado, contatos, NPS, captação e uso digital) antes de fixar qualquer meta | Produto, dados e suporte | Metas em número e os gatilhos de expandir ou pausar | Nenhuma meta em número; só a direção de melhoria |
| `T06` | Os valores de cada produto antes de exibir número: carência, liquidez, resgate parcial, custos, tributação e garantia | Produto, cálculo e compliance | US1, US4 e US6; qualquer número exibido | Parâmetros listados em P01 a P17 (P10, P16 e P17 ainda sem confirmação); até lá, líquido como estimativa e garantia sem valor inventado |
| `T07` | Desenho do piloto: quais cooperativas e cooperados, janela de observação e reversão | Produto, cooperativas e suporte | Onda 3 e a expansão | Piloto mínimo; a expansão só começa depois da decisão |
| `T08` | Escopo futuro do simulador completo, com cálculo validado e suitability | Produto e compliance | Volta do simulador ao backlog depois do trimestre | Simulador completo no backlog; entram só a prévia da operação (US4) e a comparação de títulos (US6) |

**Item de backlog (fora das pendências, não bloqueia o trimestre):** exibir como confirmada a alíquota nova de LCI e LCA (emitidos a partir de 01/01/2027) depois da regulamentação da Lei nº 15.588/2026; até lá, o líquido é estimativa (parâmetro `P17`; dono: tributário, cálculo e compliance).

Enquanto `T01` não fechar, a leitura conservadora vale: **auditoria protegida**. Enquanto `T03`/`T04` não fecharem, nenhuma promessa de “tempo real” ou SLA novo é feita ao cooperado ou às cooperativas.

---

## 4. Critérios de decisão em ordem de prioridade

A priorização não usa soma ponderada em que captação compense risco de conduta. Os critérios seguem **ordem de prioridade estrita** (como num dicionário): um critério superior não é compensado por ganho em critério inferior. Só se compara o critério seguinte quando o anterior empata ou está satisfeito.

| Ordem | Critério | Pergunta de corte |
|---|---|---|
| 1 | **Conformidade e guardrails** | Cria ou mantém risco regulatório, de auditoria, divergência financeira ou promessa indevida? Se sim, não entra — ou entra só a correção. |
| 2 | **Confiança e sucesso da jornada** | Ajuda o cooperado a confirmar, entender, acompanhar e movimentar sem ajuda? |
| 3 | **Redução de contato e reclamação evitável** | Diminui invisibilidade, erro genérico, dúvida de carência/líquido e atendimento assistido? |
| 4 | **Dependência e destravamento** | É pré-condição para outras entregas confiáveis (dado, estado, cálculo, conciliação)? |
| 5 | **Uso digital bem-sucedido** | Aumenta tarefa concluída no canal, não apenas acesso ou tentativa? |
| 6 | **Captação sustentável e NPS** | Sustenta captação líquida, reaplicação e NPS sem empurrar volume sobre jornada quebrada? |
| 7 | **Custo, risco de entrega e reversibilidade** | Cabe na capacidade, tem dependência controlável e pode ser pausado/revertido? |

**Diagrama 1 — Decisão por ordem de prioridade aplicada a cada demanda**

```mermaid
flowchart TB
    A["Demanda candidata"] --> B{"1 · Fere guardrail<br/>ou auditoria?"}
    B -- "Sim" --> X["Não entra<br/>ou entra só a correção"]
    B -- "Não" --> C{"2 · Melhora confirmar,<br/>entender, acompanhar<br/>ou movimentar?"}
    C -- "Não" --> Y["Adiar<br/>fora do trimestre"]
    C -- "Sim" --> D{"3–4 · Reduz contato evitável<br/>ou destrava base confiável?"}
    D -- "Não" --> Z["Escopo elástico<br/>Onda 3 ou próximo ciclo"]
    D -- "Sim" --> E{"5–7 · Sustenta digital/captação<br/>e cabe com reversão?"}
    E -- "Não" --> Z
    E -- "Sim" --> F["Entra reorganizada<br/>na onda correspondente"]
```

Leitura: simulador e prateleira podem pontuar em captação (critério 6), mas perdem antes — dependem de cálculo e dado confiáveis (critérios 1, 2 e 4) e não corrigem acompanhar. Cache pontua em performance, mas só entra condicionado a data freshness (critério 1). Auditoria não é comparada: é guardrail (critério 1).

---

## 5. De-para: demanda × US × decisão

As sete US são: US1 posição completa; US2 estado e linha do tempo; US3 histórico consolidado; US4 prévia de elegibilidade e consequência; US5 bloqueio e falha com motivo; US6 comparar RDC, LCI e LCA; US7 data freshness, conciliação e rastreabilidade. Épicos: E1 acompanhar, E2 movimentar com regra clara, E3 decidir e confiar no dado.

| # | Demanda do planejamento | US / épico relacionados | Decisão | Justificativa pela ordem de prioridade |
|---|---|---|---|---|
| 1 | Evolução da API de aplicação e resgate para performance | US4, US5 (E2); sustenta US2 | **Entra reorganizada** | Performance sem prévia e erro semântico só acelera o bloqueio. Entra como movimentar com regra clara, com idempotência, revalidação e motivo acionável |
| 2 | API de histórico de movimentações em renda fixa | US3 (E1), sustentada por US7 | **Entra reorganizada** | Histórico só gera confiança se fechar com posição e estado; entra conciliado, com data-base e paginação definida |
| 3 | Carga de saldo em D0 em vez de D1 | US1, US7 (E1/E3); alimenta US3 | **Entra como componente, sem promessa isolada, e só se `T03` provar viabilidade** | D0 reduz atraso, mas não elimina estado intermediário. Entra junto de posição, data freshness visível e degradação transparente |
| 4 | Controle de margem de renda variável — auditoria externa | Fora das US de renda fixa; guardrail do trimestre | **Protegida** | Conformidade não disputa valor de jornada. Só muda com `T01` fechado e decisão formal de risco |
| 5 | API de simulador de investimento | Parcialmente US4/US6; simulador completo fora | **Reduzida e adiada na forma completa** | Prévia de consequência da operação real entra; simulador livre completo espera cálculo validado, regras fechadas (`T06`) e suitability (`T08`) |
| 6 | Cache para APIs de consulta | US1, US3, US6, US7 | **Entra condicionado** | Cache só onde houver TTL, invalidação por evento e data-base/idade do dado. Estado da solicitação sem cache compartilhado |

### 5.1 Demandas e pedidos fora do planejamento original

| Pedido | Decisão | Motivo |
|---|---|---|
| Tesouro Direto, LF e novos fundos | **Fora do trimestre** | Prateleira nova escala a mesma opacidade para produtos mais complexos e consome a capacidade da correção |
| Recomendação personalizada | **Fora do trimestre** | Exige suitability, perfil, objetivo e risco; sem isso, captação de curto prazo vira dano de conduta |
| Resgate automático e automações | **Fora do trimestre** | Automatizar sobre estado e regra ainda não confiáveis amplia erro silencioso |
| Redução do valor mínimo | **Fora do trimestre** | Sem distribuição de tickets nem natureza da regra (produto, funding ou parametrização), é aposta, não decisão |
| Redesenho integral do canal | **Fora do trimestre** | O gargalo é dado, estado e regra exposta; redesenho sem base troca a vitrine e mantém a invisibilidade |
| Comparação RDC/LCI/LCA além da taxa bruta | **Entra (US6)** | É informação de decisão com regra do produto, não prateleira nova nem recomendação |

---

## 6. O que entra, o que é reorganizado e o que fica fora

### 6.1 Entra no trimestre

- **E1 — Acompanhar o investimento:** US1 posição completa consolidada e por operação; US2 estado e linha do tempo da solicitação; US3 histórico consolidado conciliado.
- **E2 — Movimentar com regra clara:** US4 prévia de elegibilidade e consequência antes de confirmar; US5 bloqueio e falha com motivo e próximo passo.
- **E3 — Decidir e confiar no dado:** US6 comparar RDC, LCI e LCA além da taxa bruta; US7 data freshness, conciliação e rastreabilidade.
- **Guardrail protegido:** controle de margem de renda variável para o ponto de auditoria externa.
- **Validação:** linha de base, teste de compreensão, piloto controlado, instrumentação e critérios de expandir/pausar/reverter.

### 6.2 É reorganizado

| Antes (entrega isolada) | Depois (componente da solução) |
|---|---|
| Performance de aplicação/resgate | Aceite com estado, prévia, revalidação, idempotência e erro semântico (US2, US4, US5) |
| Histórico de movimentações | Histórico conciliado com posição e eventos de estado (US3 + US7) |
| Carga D0 (se `T03` provar) | Data freshness da posição final com data-base, idade do dado e estado `DESATUALIZADA` quando aplicável (US1 + US7) |
| Cache de consulta | Cache condicionado a TTL, invalidação por evento e transparência de data freshness (US7) |
| Simulador | Prévia da operação real (US4) e comparação por regra do produto (US6); simulador livre completo adiado |

### 6.3 Fica fora — e quando reentra

| Fora do trimestre | Condição de reentrada |
|---|---|
| Simulador completo | Cálculo e regras validados (`T06`), base de posição confiável em produção, desenho de suitability (`T08`) |
| Tesouro Direto, LF, novos fundos | Jornada atual confiável e capacidade sem retirar guardrail nem caminho crítico |
| Recomendação personalizada | Suitability, governança de conduta e evidência de que comparação informativa não basta |
| Automações, alertas e resgate automático | Estado, regra e conciliação estáveis, com reversão e comunicação aprovadas |
| Redução do valor mínimo | Evidência de tickets, natureza da regra e impacto em funding/captação |
| Redesenho integral do canal | Depois que dado, estado e erro estiverem resolvidos; então o gargalo passa a ser experiência |

Adiar não é descartar. Cada item fora tem condição de reentrada para não voltar por pressão comercial sem a base que o torna seguro.

---

## 7. Ordenação em ondas 0–3

As ondas ordenam dependência e risco, não apenas valor percebido. Nenhuma onda promete ao cooperado o que a onda anterior ainda não provou.

| Onda | Objetivo | Entregas | Critério de saída |
|---|---|---|---|
| **0 — Proteger e medir** | Fechar guardrail e linha de base | `T01` encaminhado com dono e evidência; linha de base (`T05`); taxonomia de erro; regras `T06` em fechamento; instrumentação mínima | Auditoria com plano protegido; métricas de partida registradas; nenhum número novo prometido sem fonte |
| **1 — Visível e acompanhável** | Acabar com a invisibilidade | US2 estado/linha do tempo; US1 posição com bruto/líquido, vencimento, carência e data-base; US7 data freshness/conciliação mínima; D0 como componente (só se `T03` provar) | Solicitação aceita fica acompanhável; pendente nunca é somado como liquidado; divergência é detectável |
| **2 — Movimentar sem tentativa e erro** | Reduzir bloqueio e contato evitável | US5 erro semântico; US4 prévia e revalidação; US3 histórico conciliado; performance e cache condicionado | Erro genérico cai; prévia não vira promessa; histórico fecha com posição; cache não mascara dado velho |
| **3 — Decidir, pilotar e expandir** | Sustentar decisão e provar resultado | US6 comparação completa; piloto controlado (`T07`); expansão gradual; leitura de NPS, digital e captação | Guardrails estáveis e jornada melhor no piloto antes de expandir; decisão registrada de expandir, ajustar, pausar ou reverter |

**De-para: Fatias 0–3 × ondas.** A seção 20 de `solucao/restricoes-solucao-priorizada.md` descreve a implantação em fatias; a tabela abaixo é só um mapa para a onda correspondente. **Não cria escopo novo:** quem manda no que entra e quando são as ondas e os cenários de capacidade desta seção.

| Fatia (seção 20) | Onda correspondente | Diferença registrada |
|---|---|---|
| 0 · Diagnóstico e contrato | Onda 0 · Proteger e medir | Sem diferença relevante: linha de base, taxonomia de erro, contrato, regras em fechamento (`T06`) e auditoria (`T01`) |
| 1 · Confiança mínima pós-aplicação | Onda 1 · Visível e acompanhável | O **erro semântico** (US5) está na Fatia 1, mas a entrega dele fica na **Onda 2** (a Onda 0 só padroniza a taxonomia); no cenário C ele continua no piso |
| 2 · Conferência e data freshness | Ondas 1 e 2 | Dividida: D0 (só se `T03` provar) e conferência mínima (US7) na Onda 1; histórico (US3), cache com condições e performance na Onda 2. A prévia da operação (US4) não aparece nas fatias e entra na Onda 2 |
| 3 · Decisão mais informada | Onda 3 · Decidir, pilotar e expandir | Só a comparação de títulos (US6) cabe no trimestre. A **informação padronizada de produto** cabe só como o catálogo de campos comparáveis da US6: preparada desde a Onda 0 e promovida na Onda 3 quando `T06` fechar; conteúdo além disso fica fora. **Alertas** de vencimento e fim de carência, rentabilidade com comparação ao CDI e a base para o simulador **ficam fora do trimestre** (seção 6.3); a comparação com CDI só entra se `T06` fechar |

**Épico × onda.** Épico agrupa histórias por resultado; onda é a ordem de entrega: o E2 (US4, US5) é entregue na Onda 2, junto com US3 e o cache condicionado. O nome do épico não é o nome da onda.

**Diagrama 2a — Ondas do trimestre: roadmap em 13 semanas**

**Premissa ilustrativa, a confirmar em `T02` (dono: produto, líder técnico e gestão de capacidade):** sprints de duas semanas (seis, mais uma semana de sobra) e a escala S1 a S13 servem só para mostrar ordem e sobreposição, não prazo. A largura de cada barra mostra só a ordem de grandeza (P, M ou G), não uma estimativa: é uma proposta, não compromisso, até `T02` e `T05` fecharem. As cores indicam a que cenário pertence cada item: verde-azulado é o escopo mínimo (cenário C, piso proposto, a aprovar); azul entra a partir do cenário B (inclusive o cache pontual, com TTL e invalidação provados, e a comparação essencial de títulos, US6, de tamanho M; a carga D0 só entra se `T03` provar viabilidade, senão o saldo fica no dia seguinte com data-base explícita); laranja só no cenário A (a expansão gradual, que só começa depois da decisão de expandir, nunca por calendário); roxo é o que está protegido; a barra lilás tracejada “Fechar T02 · T06” é pendência com dono, sem duração (a posição de “Fechar T02 · T06” e da “Expansão” indica ordem, não data): `T02` (produto, TL e gestão de capacidade) confirma capacidade e tamanhos, e `T06` (produto, cálculo e compliance) fecha as regras de RDC, LCI e LCA (carência, liquidez, resgate parcial, custos, tributação e garantia) e abre o caminho crítico; a taxonomia de erros é da Onda 0; verde-claro já está no ar; cinza tracejado ficou no backlog, no tempo original, apenas ilustrativo.

![Roadmap de 13 semanas com ondas, frentes, decisões go/no-go e o que fica no backlog](../assets/diagramas/roadmap-13-semanas.png)

**Diagrama 2b — Ondas do trimestre: decisão de saída em BPMN 2.0**

Cada onda é um subprocesso (o sinal +). Ao fim de cada uma há um ponto de decisão sobre o critério de saída. Se não for cumprido nas ondas 0 a 2, o caminho é cortar o opcional e reordenar, sem somar escopo (seções 8.2 e 11); se ainda não couber, a decisão sobe formalmente, com o risco registrado. Só o portão da onda 3 (guardrails e jornada) leva a ajustar, pausar ou reverter (seção 12).

![Ondas do trimestre em BPMN 2.0](../assets/diagramas/ondas-bpmn.svg)

**Diagrama 2c — Ondas do trimestre: versão em texto (Mermaid)**

```mermaid
flowchart LR
    O0["Onda 0<br/>Proteger e medir<br/>auditoria + linha de base"] --> G0{"Critério<br/>de saída?"}
    G0 -- "Sim" --> O1["Onda 1<br/>Visível e acompanhável<br/>US1 · US2 · US7 · D0 (só se T03 provar)"]
    O1 --> G1{"Critério<br/>de saída?"}
    G1 -- "Sim" --> O2["Onda 2<br/>Movimentar sem tentativa e erro<br/>US3 · US4 · US5 · cache condicionado"]
    O2 --> G2{"Critério<br/>de saída?"}
    G2 -- "Sim" --> O3["Onda 3<br/>Decidir, pilotar e expandir<br/>US6 · piloto · expansão gradual"]
    O3 --> D{"Guardrails e<br/>jornada ok?"}
    D -- "Sim" --> E["Expandir"]
    D -- "Não" --> F["Ajustar, pausar<br/>ou reverter"]
    G0 -- "Não" --> C["Cortar o opcional e reordenar, sem somar escopo<br/>se ainda não couber, a decisão sobe formalmente"]
    G1 -- "Não" --> C
    G2 -- "Não" --> C
```

Observações de ordenação:

- US6 pode ter conteúdo e regra preparados desde a Onda 0, mas só é promovida como decisão completa quando `T06` fechar; comparação com garantia ou tributação inventada é pior que comparação ausente.
- Cache amplo não antecede D0 nem data freshness provada. Cache pontual e seguro pode entrar na Onda 2 com TTL e invalidação provados.
- Piloto não é sinônimo de lançamento. Expandir exige guardrail e jornada, não apenas ausência de incidente.

---

## 8. Dependências e caminho crítico

### 8.1 Dependências principais

| Dependência | Sustenta | Se atrasar |
|---|---|---|
| Ponto de auditoria (`T01`) | Faixa protegida do trimestre | Não se financia escopo novo com ela; reordenar exige decisão formal |
| Regras de produto e cálculo (`T06`) | US1, US4, US6 | Exibir só o que tem fonte; bloquear número sem premissa |
| Estado da solicitação e eventos (US2) | US1, US3, comunicação | Aciona o Plano B da seção 11.5: estado mínimo registrado na borda e desfecho por conciliação; sem nem isso, a posição continua cega para pendente |
| Data freshness e conciliação (US7) | US1, US3, confiança | Histórico e posição podem divergir; piloto não expande |
| Carga D0 (`T03`) | Data freshness da posição final | Manter D1 com data-base explícita e estado acompanhável; não prometer D0 |
| Diagnóstico de performance (`T04`) | Cache e evolução de API | Cache fica restrito; não mascarar causa raiz |
| Linha de base e instrumentação (`T05`) | Validação e gatilhos | Sem prova de melhora; expansão vira opinião |
| Piloto e suporte (`T07`) | Expansão segura | Não expandir por calendário |

**Diagrama 3 — Caminho crítico**

```mermaid
flowchart LR
    T06["T06 · Regras e cálculo"] --> US1["US1 · Posição completa"]
    T06 --> US4["US4 · Prévia"]
    T06 --> US6["US6 · Comparação"]
    US2["US2 · Estado e linha do tempo"] --> US1
    US2 --> US3["US3 · Histórico"]
    US7["US7 · Data freshness e conciliação"] --> US1
    US7 --> US3
    D0["D0 · Carga de saldo (se T03 provar)"] --> US7
    US5["US5 · Erro semântico"] --> US4
    US1 --> PIL["Piloto controlado"]
    US3 --> PIL
    US4 --> PIL
    PIL --> EXP["Expansão gradual"]
    AUD["Auditoria externa<br/>capacidade reservada"] -. "não financia escopo" .-> PIL
```

O caminho crítico passa por **regra/cálculo → estado → posição conciliada → piloto**. D0 e cache melhoram data freshness e performance, mas não substituem estado nem conciliação. Se o caminho crítico atrasar, corta-se escopo opcional da Onda 3 — não se corta conciliação, teste de borda ou suporte ao piloto.

### 8.2 Folgas e cortes pré-acordados

Ordem de corte se a capacidade apertar, da primeira para a última:

1. enriquecimentos de comparação além do essencial da US6;
2. cache amplo de consulta, mantendo apenas cache seguro e provado;
3. refinamentos de histórico além do conciliado e paginado;
4. expansão do piloto para novas cooperativas.

Nunca cortar primeiro: auditoria protegida e o escopo mínimo — estado acompanhável, posição completa com data-base e erro semântico — além de conciliação, acessibilidade, instrumentação e comunicação de suporte, que são sustentação obrigatória do escopo mínimo, não itens dele.

---

## 9. Custo de oportunidade

Toda escolha aqui tem um preço nomeado. Esconder o preço não elimina o custo; só o transfere para o cooperado, para a cooperativa ou para o próximo trimestre.

| Escolha | Ganho esperado | Custo de oportunidade aceito |
|---|---|---|
| Reorganizar as seis demandas na solução | Jornada coerente: confirmar, entender, acompanhar e movimentar | Menos entregas “separadas” para reportar; exige coordenação entre core, dados e canais |
| Proteger a auditoria | Conformidade e credibilidade do planejamento | Capacidade indisponível para acelerar jornada; pressão por escopo precisa sair de outro lugar |
| Adiar simulador completo | Evita simulação errada e sensação de engano | Perde apelo comercial imediato; prévia da operação real cobre parte da necessidade |
| Adiar prateleira nova | Foco em RDC, LCI e LCA e na dor atual | Cooperativas que pediram Tesouro/LF/fundos esperam; captação por novidade não vem neste trimestre |
| Condicionar cache a data freshness | Performance sem acelerar dado velho | Ganho de latência pode ser menor ou mais lento que cache indiscriminado |
| Entregar D0 como componente, não promessa | Data freshness com estado e data-base honestos | Comunicação menos “vendável” que “tempo real”; exige explicar janela e previsão |
| Pilotar antes de expandir | Prova com guardrail antes de escalar risco | Resultado de NPS/captação demora mais para aparecer em escala |
| Não reduzir valor mínimo agora | Evita aposta sem evidência de ticket/funding | Barreira de entrada de R$ 1.000 permanece neste trimestre |

Custo de oportunidade da alternativa rejeitada — manter tudo e somar a solução — seria o pior dos mundos: trimestre estourado, corte silencioso de qualidade, auditoria em risco e cooperado recebendo novidade sobre base não confiável.

---

## 10. Riscos do trade-off

| Risco | Causa | Mitigação no plano |
|---|---|---|
| Divergência financeira exibida | Posição, histórico e saldo não conciliados | US7, tolerância e divergência explícita; piloto pausa se houver divergência relevante |
| Pendente lido como liquidado | Estado mal comunicado | US2 com linha do tempo, previsão e linguagem testada; nunca somar pendente à posição final |
| Líquido incorreto ou lido como garantido | Regra tributária/cálculo incompleto (`T06`) | Premissa visível, exemplos de borda, revalidação na confirmação |
| Líquido de LCI/LCA errado na virada de regra tributária | Mudança de lei em 01/01/2027 (Lei nº 15.588/2026, regulamentação pendente; item de backlog) com estoque preservado | Regra por lote e por data de emissão (`P17`); sem regra confirmada, líquido como estimativa; nenhum lote antigo recalculado |
| Cache acelerar dado desatualizado | TTL/invalidação mal desenhados | Cache condicionado, data-base/idade do dado, invalidação por evento |
| D0 virar promessa de tempo real | Comunicação comercial à frente da operação | Falar em data-base e previsão; estado cobre janela, feriado e falha |
| Auditoria tratada como elástica | Pressão por capacidade | Faixa protegida; mudança só com `T01` e decisão formal |
| Captação empurrada sobre jornada quebrada | Meta de +10% lida isolada | Ordem de prioridade: guardrail e jornada antes de captação |
| Cooperativa sem resposta para o cooperado | Mudança de estado/erro sem suporte preparado | Comunicação e roteiro de suporte antes do piloto (seção 13) |
| Piloto não representativo | Cooperativa madura demais | Desenho do piloto (`T07`) com comparação e verbatins |
| Escopo elástico virar obrigatório | Pressão por “só mais isso” | Ordem de corte pré-acordada e regra: entrou algo, sai algo nomeado |

---

## 11. Cenários de atraso: auditoria, D0, cache e eventos do core

Atraso não é exceção neste trimestre; é cenário planejado. Cada cenário abaixo já tem resposta para não virar improviso nem promessa quebrada.

**Diagrama 4 — Cenários de atraso e resposta**

```mermaid
flowchart TB
    A{"O que atrasou?"} --> B["Auditoria externa"]
    A --> C["Carga D0"]
    A --> D["Cache / performance"]
    B --> B1["Manter capacidade reservada<br/>cortar escopo opcional"]
    C --> C1["Manter estado acompanhável<br/>data-base explícita em D1"]
    D --> D1["Restringir cache<br/>não mascarar dado velho"]
    B1 --> E["Reordenar ondas<br/>sem somar escopo"]
    C1 --> E
    D1 --> E
    E --> F["Comunicar cooperativas<br/>e suporte"]
```

### 11.1 Auditoria atrasa ou exige mais evidência

- **Não** financiar a diferença com corte de conciliação, estado ou erro semântico.
- Cortar na ordem pré-acordada: enriquecimento de US6, cache amplo, refinamento de histórico, expansão do piloto.
- Se o prazo/consequência (`T01`) impuser escolha entre auditoria e caminho crítico, a decisão sobe formalmente com risco registrado — não é decisão silenciosa do backlog.
- Comunicação: cooperativas recebem novo horizonte de expansão, sem detalhe indevido do ponto de auditoria.

### 11.2 D0 atrasa

- A solução **não** desmorona: US2 mantém a operação acompanhável e US1/US7 exibem data-base e idade do dado.
- Não prometer D0 no canal nem em material de cooperativa enquanto `T03` não estiver provado em produção.
- Priorizar estado, previsão e degradação transparente; D0 entra quando a carga provar janela, reprocessamento e horário de conclusão.
- Métrica de data freshness continua medida; atraso de D0 aparece como idade do dado, não como reclamação surpresa.

### 11.3 Cache ou performance não entrega o esperado

- Restringir cache ao que tiver TTL, invalidação por evento e data-base; estado da solicitação segue sem cache compartilhado.
- Não trocar data freshness por latência: resposta rápida com dado velho reprova no critério 1.
- Voltar ao diagnóstico (`T04`): endpoint, consulta, carga e pico têm causas diferentes e correções diferentes.
- Se performance em pico continuar bloqueando a jornada, ela sobe na Onda 2 — financiada por escopo opcional, não por guardrail.

### 11.4 Atraso combinado

Se dois ou mais cenários ocorrerem juntos, o trimestre entrega o escopo mínimo — auditoria protegida, estado acompanhável, posição completa com data-base, erro semântico e piloto menor — e adia expansão. Entregar menos, confiável, é melhor que entregar tudo, duvidoso.

---

### 11.5 Core não expõe eventos de solicitação no trimestre

- **Gatilho:** na DoR da Onda 1, core/liquidação não confirmam eventos de aceite, liquidação, rejeição e falha com dono e prazo. A decisão de acionar o fallback é de produto + arquitetura + core, registrada antes de codificar US2 — não é descoberta no meio da onda.
- **Plano B (fallback):** a solicitação é registrada na borda da API de investimentos no aceite, com estado mínimo (`ACEITA_PENDENTE_LIQUIDACAO` e previsão) e desfecho fechado por conciliação com `MOVIMENTO`/`POSICAO`: com movimento e posição correspondentes, o desfecho fecha como liquidado, com o estado final conforme a máquina da aplicação (`LIQUIDADA_PENDENTE_POSICAO` e depois `ATIVA`). Ausência de movimento após a janela vira divergência tratada, nunca sucesso presumido: a solicitação segue em `FALHOU`, sem estado novo, com o código `MOVIMENTO_NAO_CONFIRMADO` (proposto) e alerta operacional. `FALHOU` com `MOVIMENTO_NAO_CONFIRMADO` não é retentável: aguarda conciliação (`podeTentarNovamente: false`), para não duplicar uma aplicação que pode ter liquidado.
- **O que muda para o cooperado:** a aplicação deixa de ser invisível e o desfecho é explicável, mas não há estados intermediários finos nem linha do tempo completa neste trimestre; `podeCancelar` significa dentro da janela e sem evidência de liquidação, com confirmação pelo desfecho.
- **O que não muda:** tamanhos relativos e ondas. O Plano B troca dependência de evento do core por conciliação na borda — continua frente **G**, financiada pelos mesmos adiamentos. Estados finos reentram quando houver eventos do core, sem redesenhar o contrato.

---

## 12. Gatilhos para expandir, pausar ou reverter

Metas numéricas finais só depois da linha de base (`T05`). Inventar percentual antes de medir seria precisão enganosa. Os gatilhos abaixo são qualitativos e de guardrail, a serem quantificados com a linha de base e registrados antes do piloto.

**Diagrama 5 — Estados de decisão do piloto e da expansão**

```mermaid
stateDiagram-v2
    [*] --> Piloto
    Piloto --> Expandir: guardrails estáveis e jornada melhor
    Piloto --> Ajustar: dado correto, compreensão fraca
    Piloto --> Pausar: divergência, duplicidade ou reclamação grave
    Ajustar --> Piloto: linguagem, estado ou escopo corrigidos
    Pausar --> Piloto: causa corrigida e evidência registrada
    Pausar --> Reverter: risco maior que benefício
    Expandir --> Pausar: guardrail piora em escala
    Expandir --> [*]: expansão concluída com leitura de resultado
    Reverter --> [*]
```

| Decisão | Gatilho |
|---|---|
| **Expandir** | Guardrails estáveis, jornada melhor, contato/reclamação em queda e nenhuma divergência financeira relevante |
| **Ajustar** | Dado correto, mas cooperado não entende estado, líquido ou próximo passo |
| **Pausar** | Divergência, duplicidade, líquido incorreto, aumento de reclamação grave ou indisponibilidade em pico |
| **Reverter** | Risco financeiro, operacional ou de conduta maior que o benefício observado |
| **Repriorizar** | Jornada melhora, mas captação não responde; avaliar simulador, ticket ou prateleira como próximo gargalo — no próximo ciclo, com condição de reentrada |

Regras dos gatilhos:

- [ ] Nenhuma expansão por calendário sem leitura de guardrail e jornada.
- [ ] Pausa não exige provar dano em escala; divergência relevante já basta.
- [ ] Reversão precisa estar ensaiada antes do piloto, não inventada durante o incidente.
- [ ] NPS, captação e uso digital são lidos depois, sem confundir campanha, taxa ou sazonalidade com efeito da solução.

---

## 13. Comunicação para cooperativas, suporte e consumidores da API

Trade-off sem comunicação vira surpresa na agência — e contrato novo sem comunicação vira incidente de integração. Cooperativas e suporte precisam saber o que muda, o que não muda e o que responder, antes do cooperado perguntar; os times que consomem a API precisam saber o que muda, quando homologar e quando entra em produção, antes de o erro aparecer no canal.

A comunicação aos consumidores da API v2 — plano por audiência e momento, modelo de e-mail de abertura de homologação, guia de migração v1 → v2, checklist de homologação, rollout por feature flag e depreciação da v1 — está em [`comunicacao-e-migracao-api.md`](../api/comunicacao-e-migracao-api.md), com o registro de mudanças no [`changelog da API`](../api/changelog-api-renda-fixa.md). Resumo do compromisso: cada onda passa por GMUD aprovada — risco, janela, evidência de homologação, rollback ensaiado e go/no-go no checkpoint — e o comunicado técnico aos consumidores referencia essa GMUD; anúncio na Onda 0, homologação aberta antes do go-live de cada onda com contrato congelado e massa de teste, lembrete de prazo, piloto monitorado por consumidor e depreciação formal da v1 com janela de coexistência e uso residual medido. Datas são marcos relativos por onda, a preencher no planejamento; ninguém descobre a mudança em produção.

### 13.1 Mensagens centrais

| Público | Mensagem |
|---|---|
| Cooperativas singulares | O trimestre prioriza o cooperado enxergar e acompanhar o investimento com confiança; prateleira nova e simulador completo vêm depois da base confiável |
| Suporte e atendimento | Estado, previsão, carência, líquido e motivo de erro passam a ter linguagem única; erro genérico deixa de ser resposta aceitável |
| Cooperado | Você consegue confirmar a solicitação, acompanhar o estado, ver líquido/vencimento/carência e entender o próximo passo quando algo bloqueia |
| Gestão | Auditoria protegida, escopo reorganizado e expansão condicionada a guardrail; captação sustentável vem depois de confiança |

### 13.2 O que não prometer

- [ ] Não prometer “tempo real” enquanto D0 e data freshness não estiverem provados.
- [ ] Não prometer simulador completo, produto novo ou redução de mínimo neste trimestre.
- [ ] Não tratar prévia como valor garantido; premissa e revalidação fazem parte da comunicação.
- [ ] Não anunciar expansão antes do piloto cumprir os gatilhos.

### 13.3 Roteiro mínimo de suporte

Para cada tema, suporte recebe explicação, o que o cooperado vê no canal e quando escalar:

| Tema | Resposta esperada |
|---|---|
| “Apliquei e não aparece” | Mostrar estado e previsão da solicitação; diferenciar aceita, liquidada e posição atualizada |
| “Quanto tenho líquido?” | Explicar bruto, impostos/custos e premissa da data de cálculo |
| “Por que não consigo resgatar?” | Motivo semântico: carência, janela, saldo, limite ou indisponibilidade — com próximo passo e data quando houver |
| “O saldo está desatualizado” | Data-base e idade do dado, sem inventar horário de atualização |
| “O histórico não fecha” | Escalar como divergência; não orientar o cooperado a “esperar que acerta” sem registro |

---

## 14. DoR e DoD do trimestre

### 14.1 Definition of Ready (DoR) — antes de iniciar cada onda

- [ ] TBD bloqueante da onda fechado ou com decisão conservadora registrada (`T01`–`T08`).
- [ ] US da onda com DoR própria atendida em `epicos-historias.md`, incluindo parâmetros P01–P17 aplicáveis.
- [ ] Regras de produto e cálculo com fonte (`T06`); nenhum número sem premissa.
- [ ] Linha de base e instrumentação prontas para medir o que a onda promete melhorar.
- [ ] Dependências de core, dados, canais e suporte nomeadas, com dono.
- [ ] Comunicação de cooperativa/suporte preparada para o que muda na onda.
- [ ] Critério de corte e reversão da onda registrados.

### 14.2 Definition of Done (DoD) — para considerar o trimestre entregue

- [ ] Auditoria externa com ponto resolvido ou evidência/plano formalmente aceito (`T01`).
- [ ] US1–US7 com DoD própria atendida, ou redução registrada na ordem de corte pré-acordada.
- [ ] Posição, estado e histórico conciliados, sem divergência relevante aberta.
- [ ] Erro genérico reduzido e motivos semânticos em produção com próximo passo.
- [ ] Data freshness com data-base/idade do dado; cache somente onde TTL e invalidação estiverem provados.
- [ ] Piloto executado com leitura de guardrails e jornada; decisão de expandir, ajustar, pausar ou reverter registrada.
- [ ] Suporte e cooperativas com roteiro atualizado e canais de escalação funcionando.
- [ ] Itens fora do trimestre com condição de reentrada registrada para o próximo ciclo.
- [ ] Nenhuma promessa de simulador completo, prateleira nova, tempo real ou redução de mínimo feita sem a base correspondente.

---

## 15. Conclusão

O trade-off deste trimestre não é escolher entre cooperado e planejamento. É reconhecer que o planejamento já estava cheio e que as seis demandas, separadas, não garantiam a jornada.

A decisão reorganiza performance, histórico, D0 (só se `T03` provar viabilidade) e cache como componentes da posição confiável e acompanhável; reduz o simulador à prévia da operação real e à comparação por regra do produto; protege o ponto de auditoria externa; e adia prateleira, recomendação, automações, redução de mínimo e redesenho integral até que a base mereça esse escopo.

Se o trimestre entregar auditoria protegida, solicitação acompanhável, posição conciliada com líquido, vencimento e carência, erro explicável e piloto com guardrail estável, ele terá criado a condição para NPS, canal digital e captação crescerem sem empurrar volume sobre desconfiança. O próximo gargalo — simulador, ticket ou prateleira — poderá então ser atacado com evidência, não com pressa.
