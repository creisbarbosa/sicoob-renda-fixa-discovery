# Comunicação, migração e rollout — API de Renda Fixa v2

> **Antes de ler:** Este documento explica como avisar e preparar quem usa a API antes de cada mudança: quem precisa saber, quando e como. GMUD é o processo formal de aprovar mudanças em produção. Termos no [glossário](../entrega/glossario.md).

> **Proposta para case, com sistema fictício.** Datas são marcos relativos por onda, com campos `[data]` a preencher no planejamento real; janelas em semanas são **premissa de planejamento** a confirmar com os times consumidores, não compromisso de calendário.

Contrato novo sem comunicação vira incidente de integração. Este documento define o processo de mudança (GMUD) que governa cada onda e como a v2 chega a quem consome a API — canais, suporte, operação e compliance — da abertura da homologação à depreciação da v1. Ele acompanha o [changelog](changelog-api-renda-fixa.md), a [documentação técnica](documentacao-tecnica-api.md) e o [trade-off do trimestre](../handoff/tradeoff-backlog.md), que ordena as ondas 0–3.

## Resumo: a sequência de cada etapa em 8 passos

1. **Abre a GMUD da etapa:** descreve o que muda e o risco, define a janela de implantação, o plano para voltar atrás e quem aprova (seção 2).
2. **Envia o comunicado técnico por e-mail** aos times que usam a API, citando o número da GMUD e as datas aprovadas (seções 4 e 5).
3. **Publica o changelog e o guia de migração:** o changelog lista o que mudou; o guia mostra como passar da v1 para a v2 (seção 6).
4. **Libera testes com dados de exemplo:** cada time homologa a etapa antes de ir para produção (seção 6.3).
5. **Libera aos poucos, com feature flag:** ativa para um grupo pequeno e desliga se algo der errado (seção 7).
6. **Avisa suporte e cooperativas:** um comunicado externo, numerado, sai a cada etapa, junto com o roteiro de suporte (seção 4).
7. **Mantém v1 e v2 juntas por um período:** nenhum time é obrigado a migrar de uma vez (seção 6.4).
8. **Desativa a v1 formalmente:** só depois de anunciar a data e de o uso restante ser zero ou ter exceção registrada (seção 6.4).

## 1. Princípios

1. **Ninguém descobre a mudança em produção.** Toda mudança de contrato é anunciada antes da homologação, com changelog, guia de migração e canal de dúvidas.
2. **Homologação antes de produção, por onda.** Cada onda abre homologação com contrato congelado daquela onda; produção só depois do aceite dos consumidores da onda e dos guardrails do piloto.
3. **Coexistência, não big bang.** v1 e v2 operam juntas durante a janela de migração; depreciação é formal, medida e anunciada com data — remoção sem uso residual zerado ou exceção registrada não acontece.
4. **Compatibilidade declarada.** Cada mudança diz se é aditiva, exige ação ou é breaking (ver changelog). Breaking só em versão maior nova.
5. **Mesma verdade para todos.** Canal, suporte e cooperativa leem o mesmo estado e a mesma linha do tempo; a comunicação de suporte sai junto com a dos canais, não depois.
6. **A GMUD governa, o comunicado comunica.** Cada onda e cada mudança relevante em produção passam por GMUD (Gestão de Mudanças) aprovada — é ela que autoriza janela, risco e rollback. Para dentro, o e-mail/comunicado técnico aos times consumidores referencia o número da GMUD e as datas aprovadas nela; para fora — cooperativas e demais consumidores externos, que são instituições separadas — a mesma mudança sai como **comunicado externo numerado**, com período de certificação/homologação e data de entrada em produção, nos moldes que o mercado financeiro já reconhece. Comunicado sem GMUD aprovada não promete data.

## 2. Processo de mudança — GMUD por onda

Mudança em API de produção não é só deploy: é compromisso com quem consome. Por isso cada onda — e qualquer mudança relevante fora de onda — abre uma **GMUD** (requisição de mudança, no processo de Gestão de Mudanças) antes da abertura da homologação, e é a GMUD aprovada que autoriza a janela de implantação. O comunicado técnico/e-mail da seção 5 é a comunicação dessa mudança aos consumidores, sempre vinculado ao número da GMUD; o changelog registra o que mudou no contrato. GMUD, comunicado e changelog contam a mesma história em três registros: autorização, comunicação e contrato.

### 2.1 O que a GMUD da onda contém

| Campo | Conteúdo esperado |
|---|---|
| Descrição e motivo | O que muda, por que agora e qual dor/guardrail a onda ataca, em linguagem que gestão e operação entendem sem ler o contrato |
| Escopo e consumidores impactados | Rotas/campos da onda, canais e cooperativas afetados, o que exige ação do consumidor e o que fica fora da onda |
| Classificação de risco e impacto | Risco técnico e de negócio (estado/valor/elegibilidade/autorização), impacto por consumidor e janela de maior sensibilidade (liquidação, pico) |
| Janela de implantação proposta | Data/hora `[data]`, duração, pré-requisitos e o que acontece se a janela for perdida (próxima janela, sem improviso) |
| Evidências de homologação exigidas | Checklist de homologação aceito por consumidor (seção 6.3), contract tests verdes, massa de teste usada e defeitos abertos com severidade |
| Plano de rollback ensaiado | Como reverter (feature flag, retorno à v1), o que acontece com solicitação já aceita, quem decide reverter e em quanto tempo — ensaio registrado antes do go-live, não plano teórico |
| Plano de comunicação | Comunicado técnico/e-mail aos consumidores com o número da GMUD, roteiro de suporte, office hours e canal de escalação durante a janela |
| Aprovações | Dono do produto, arquitetura/SRE e compliance quando a mudança toca texto de risco/garantia, regra ou conduta; risco alto passa pelo comitê de mudanças (CAB) |
| Critérios de go/no-go | Os do checkpoint da onda no trade-off: critério de saída atendido, guardrails estáveis, homologação aceita e suporte preparado — o checkpoint é a decisão de go/no-go da GMUD |
| Execução e monitoramento | Implantação na janela aprovada, piloto por feature flag, monitoramento por consumidor e plantão combinado nas primeiras janelas de liquidação |
| Revisão pós-mudança (PIR) | Registro do resultado: o que entrou, incidentes, decisão de expandir/pausar/reverter e lições para a próxima GMUD; fecha a GMUD ou gera ação corretiva com dono |

### 2.2 Trilha proporcional ao risco

Nem toda mudança merece o mesmo processo — burocratizar o aditivo só ensina o time a contornar o processo:

- **Mudança padrão (pré-aprovada, baixo risco):** campo aditivo opcional, novo código de erro semântico, correção de documentação/changelog. GMUD padrão com registro, comunicado no changelog e sem CAB; se o consumidor não precisa fazer nada, não se finge que precisa.
- **Mudança normal:** cada onda da v2, nova rota, mudança de comportamento, abertura de piloto e expansão por lote de cooperativas/canais. GMUD completa da seção 2.1, com homologação evidenciada e go/no-go no checkpoint.
- **Mudança emergencial:** correção de divergência financeira, indisponibilidade ou risco regulatório que não espera a próxima janela. Trilha curta com aprovação registrada de produto + operação/SRE (e compliance se tocar conduta), comunicado imediato aos consumidores afetados e PIR obrigatório depois — urgência acelera a aprovação, não elimina o registro.

### 2.3 GMUD, feature flag, piloto e depreciação

- A **feature flag** é o mecanismo de execução e de rollback da GMUD, não um substituto dela: ligar a flag para um lote novo de cooperativas/canais é expansão aprovada na GMUD da onda ou em GMUD própria, conforme o risco do lote.
- O **piloto** nasce dentro da GMUD da onda, com escopo, guardrails e critério de expansão declarados antes do go-live; expandir sem critério atendido exige nova decisão registrada, não entusiasmo.
- A **depreciação formal da v1** é anunciada por comunicado vinculado à GMUD correspondente, e a **remoção da v1 é uma GMUD própria**, com evidência de uso residual zerado ou exceção formal — endpoint sem equivalente na v2 fica fora da remoção, como na seção 6.4.
- Mudança de data aprovada (homologação, go-live, depreciação) atualiza a GMUD e é recomunicada com a mesma antecedência do anúncio original.

## 3. Audiências e o que cada uma recebe

| Audiência | O que precisa saber | Artefato principal |
|---|---|---|
| Times de canal (internet banking e mobile) | O que muda rota a rota, o que exige ação, homologação, massa de teste, prazos | E-mail de abertura (seção 5), changelog, guia de migração (seção 6), Swagger/OpenAPI/collection |
| Suporte e cooperativas | O que muda para o cooperado, linguagem de estado/erro, roteiro de atendimento e escalação | Comunicado externo numerado por onda (período de certificação/homologação e entrada em produção, vinculado à GMUD), roteiro de suporte do trade-off (seção 13) atualizado por onda |
| Operação e SRE | GMUD e janela aprovada, feature flags, monitoramento por consumidor, rollback e plantão | GMUD da onda, plano de rollout (seção 7), runbook e painéis |
| Compliance e produto | Textos de risco/garantia/erro aprovados, fronteira comparação × recomendação, premissas declaradas | Documentação técnica (seções 9 e 11), changelog |
| Gestão | Ondas, GMUD e risco da mudança, critérios go/no-go, adoção e risco de migração | GMUD da onda e checkpoint de onda do trade-off |

## 4. Plano de comunicação por momento

Marcos relativos à onda que entrega a mudança. **Premissa de janela:** homologação abre 3 semanas antes do go-live da onda e fica aberta até 1 semana depois, para correções de integração sem pressa; ajustar com a capacidade real dos consumidores (`T02` do trade-off).

| Momento | Quando (premissa) | Quem comunica | Para quem | Conteúdo |
|---|---|---|---|---|
| Anúncio da v2 e das ondas | Início da Onda 0, `[data]` | Produto + back-end de investimentos | Canais, suporte, operação, compliance | Por que a v2 existe, o que muda em linhas gerais, ondas, changelog e guia de migração publicados, convite para office hours |
| Abertura da homologação da onda | 3 semanas antes do go-live, `[data]` | Back-end de investimentos | Times consumidores da onda | E-mail completo da seção 5: contrato congelado da onda, ambiente, massa de teste, checklist de homologação e prazos |
| Office hours e suporte à integração | Semanal durante a homologação | Back-end + produto | Consumidores em homologação | Dúvidas de contrato, cenários de borda, revisão de contract tests |
| Lembrete de prazo | 1 semana antes do go-live, `[data]` | Produto | Consumidores ainda sem aceite | Quem já homologou, quem falta, risco de ficar na v1 e próximo passo |
| Go/no-go da onda | Checkpoint da onda, `[data]` | Produto + TL + operação | Gestão, canais, suporte, SRE | Decisão de go/no-go da GMUD da onda: critérios de saída, guardrails, evidência de homologação, rollback ensaiado e decisão registrada de liberar, pausar ou reverter |
| Go-live (piloto) | `[data]`, janela aprovada na GMUD, por cooperativa/canal via feature flag | Operação + produto | Suporte, cooperativas do piloto, canais | Número da GMUD, escopo do piloto, o que o cooperado passa a ver, monitoramento, rollback e canal de escalação |
| Pós-go-live | 1 semana após o go-live, `[data]` | Produto + dados | Gestão, canais, suporte | Adoção por consumidor, erros por código, idade do dado, contato/reclamação e decisão de expandir |
| Depreciação formal da v1 | Quando a v2 estiver em produção além do piloto, `[data]` | Produto + back-end | Todos os consumidores da v1 | Janela de coexistência, data-alvo de remoção `[data]`, uso residual por consumidor e exceção para endpoints sem equivalente |
| Remoção da v1 | Fim da janela, `[data]`, GMUD própria | Back-end + operação | Consumidores restantes | Confirmação de uso residual zerado ou exceção formal; endpoints sem equivalente seguem fora da remoção |

Regra simples: se um consumidor só souber da mudança pelo erro em produção, a comunicação falhou — e a onda seguinte não abre homologação sem corrigir o processo.

## 5. Modelo de e-mail — abertura da homologação

Modelo pronto para uso por onda. Preencher os campos `[entre colchetes]`; não enviar com campo vazio. Para cooperativas e consumidores externos, o mesmo conteúdo sai como **comunicado externo numerado** — cabeçalho com número, destinatários, período de certificação/homologação e data de entrada em produção — em vez de e-mail interno.

---

**Assunto:** [Ação necessária] API de Renda Fixa v2 — homologação da Onda [n] aberta até [data] · go-live previsto em [data] · GMUD [número da GMUD]

Olá, times de [internet banking / mobile / plataforma consumidora],

Abrimos a homologação da **Onda [n]** da API de Investimentos — Renda Fixa **v2**, mudança registrada na **GMUD [número da GMUD]**. As datas de homologação e de entrada em produção abaixo são as aprovadas nessa GMUD; qualquer alteração de data será recomunicada com a mesma antecedência e atualizada na GMUD. A v2 preserva os recursos atuais e versiona sem renomear o que já existe (com normalização de acentos no caminho e `cancelar` → `cancelamento`, detalhados no changelog). O que muda de verdade é o comportamento: o cooperado passa a acompanhar a solicitação por estado, ver posição completa com líquido, impostos, datas e data-base, e receber erro com motivo e próximo passo em vez de erro genérico.

**O que entra nesta onda**

- [Listar as rotas e campos da onda, ex.: posição completa e detalhe com líquido/datas/data freshness; solicitação com estado e linha do tempo.]
- [Listar o que fica para a onda seguinte, para ninguém homologar o que ainda não existe.]

**O que exige ação do seu time**

1. Apontar para a base `/api/v2` e para os caminhos normalizados (de-para completo no guia de migração).
2. Desembrulhar o envelope único `{mensagens, resultado}` em sucesso e erro; ler o motivo em `mensagens[]`.
3. Tratar escrita como `202 Accepted` com estado pendente — aceite não é liquidação — e acompanhar até o desfecho.
4. Enviar `Idempotency-Key` estável por intenção em aplicar, resgatar e cancelar; retry reutiliza a mesma chave.
5. Enviar o contexto do cooperado (`idCliente`, `numCooperativa`, `numConta`) no corpo e tratar `403` sem revelar recurso de outro cooperado.
6. Tratar a matriz HTTP completa (`400/401/403/404/409/422/429/503`) com código semântico; `429` com backoff, `503` com retry idempotente.
7. Exibir estado, data-base/idade do dado e motivo de bloqueio na linguagem combinada, com acessibilidade — pendente nunca somado como liquidado.

**O que é compatível e não quebra**

- Os recursos e a semântica financeira são os mesmos, exceto o cancelamento (veja abaixo); carência, liquidez e janela de liquidação não mudam.
- A v1 continua operando durante a janela de coexistência. Endpoints sem equivalente na v2 neste trimestre (posição de cliente e extratos) seguem na v1, fora da depreciação.
- Dentro da v2, evoluções futuras são aditivas; mudança incompatível só em versão maior nova, anunciada no changelog.

**O que exige ação do consumidor**

- **Cancelamento:** passa a ser da solicitação (`POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento`); é preciso guardar o `idSolicitacao` devolvido no `202`.
- **Pendentes criados antes do corte (proposta; dono: arquitetura e produto):** quem só tem o `idOperacao` não tem `idSolicitacao` na v2. A regra proposta é que esses pendentes sigam cancelando pela v1 durante a coexistência; a v2 cobre só as solicitações criadas nela.

**Documentação**

- Swagger navegável: [link]
- OpenAPI (importável): [link]
- Collection de exemplos com sucesso e erro salvos: [link]
- Documentação técnica (contrato, erros, idempotência, origem dos dados): [link]
- Changelog da API: [link]
- Guia de migração v1 → v2 e checklist de homologação: [link]

**Ambiente de homologação**

- Base: `[url de homologação]` · Autenticação/escopos: `[instruções e como solicitar credencial]`
- Massa de teste disponível: cooperado com posição em RDC/LCI/LCA, operação em carência, operação elegível, solicitação pendente, cenário de cancelamento dentro e fora da janela, dado defasado e divergência injetável. [Link ou instrução para solicitar massa.]
- Cenários mínimos esperados no aceite: os do checklist de homologação do guia de migração, incluindo carência, cancelamento 17h × 17:59, retry idempotente e dado defasado rotulado.

**Prazos**

- Homologação aberta: [data] a [data] · Aceite do seu time até: [data]
- Go/no-go da onda (decisão da GMUD [número da GMUD]): [data] · Go-live (piloto, por feature flag, na janela aprovada): [data]
- Depreciação formal da v1: anunciada em [data], com janela de coexistência até [data]

**Se o seu time não migrar**

A v1 continua funcionando durante a janela de coexistência, mas sem estado acompanhável, sem posição completa e sem erro semântico — ou seja, o cooperado do seu canal continua sem ver a solicitação pendente e recebendo bloqueio sem motivo. Depois da janela, a remoção da v1 segue o changelog: uso residual medido por consumidor e nenhuma remoção sem anúncio prévio com data. Se houver impedimento real de prazo, responda este e-mail até [data] para registrarmos a exceção e o plano — silêncio será lido como aceite do cronograma.

**Dúvidas**

Office hours semanal às [dia/hora] em [link], ou pelo canal [canal/e-mail]. Para erro de integração, envie `idCorrelacao`, rota, horário e payload sem dado sensível — é o que permite diagnosticar sem investigação manual.

Obrigado,
[Nome] · Produto de Investimentos / Back-end de Renda Fixa

---

Todas as variações referenciam a GMUD correspondente no assunto e no corpo. Variações do mesmo modelo: **lembrete de prazo** (assunto com `[Lembrete]`, corpo curto com quem falta homologar e o risco de ficar na v1), **go-live** (escopo do piloto, feature flag, monitoramento e escalação) e **depreciação** (janela, data-alvo, uso residual do destinatário e exceção dos endpoints sem equivalente). A estrutura — contexto, o que muda, ação necessária, prazos, consequência de não agir e canal de dúvidas — não muda.

## 6. Guia de migração v1 → v2

### 6.1 De-para de rotas

| v1 (case) | v2 | Leitura |
|---|---|---|
| `POST /api/v1/títulos/disponíveis` | `POST /api/v2/titulos/disponiveis` | Mesmo recurso, caminho sem acento; corpo ganha `numCooperativa`/`numConta`; resposta ganha regra, elegibilidade e data freshness |
| `GET /api/v1/cooperativas/{numCooperativa}/contas/{numConta}/posição` | `GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao` | Posição completa consolidada e por operação, com pendentes separados |
| `GET /api/v1/operacoes/{idOperacao}/detalhes` | `GET /api/v2/operacoes/{idOperacao}/detalhes` | Mesmo caminho; datas completas, líquido, impostos e elegibilidade |
| `GET /api/v1/operacoes/{idOperacao}/movimentações` | `GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes` | Histórico consolidado por conta, com filtros e cursor; não é mais só por operação |
| `POST /api/v1/titulos/aplicar` | `POST /api/v2/titulos/aplicar` (+ `.../pre-validacao`) | `202` com solicitação e estado; contexto no corpo; `Idempotency-Key` obrigatória |
| `POST /api/v1/titulos/resgatar` | `POST /api/v2/titulos/resgatar` (+ `.../pre-validacao`) | `valorSolicitado` vira `valor`; `202` com estado; prévia mostra líquido estimado |
| `POST /api/v1/operacoes/{idOperacao}/cancelar` | `POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento` | Cancelamento passa a ser da solicitação (exige ação): guardar o `idSolicitacao` do `202`; pendente criado antes do corte segue na v1 (proposta); resposta traz estado final, `podeCancelar` e `prazoCancelamento` |
| — (não existia) | `GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` | Novo: eventos da solicitação |
| — (não existia) | `GET /api/v2/solicitacoes/{idSolicitacao}` | Novo: estado da solicitação |
| `GET /api/v1/clientes/{idCliente}/posição` | Sem equivalente neste trimestre | Permanece na v1, fora da depreciação |
| `POST /api/v1/extratos/anual` · `POST /api/v1/extratos/mensal` | Sem equivalente neste trimestre | Permanecem na v1, fora da depreciação |

### 6.2 De-para de campos e comportamento

| Tema | v1 | v2 | Ação do consumidor |
|---|---|---|---|
| Envelope | Objeto/lista direto; erro `{codigo, mensagem}` | `{mensagens, resultado}` em sucesso e erro | Desembrulhar `resultado`; motivo em `mensagens[]` |
| Erro | `400 ERRO_GENERICO` para quase tudo | Matriz HTTP com código semântico, `proximoPasso`, `podeTentarNovamente`, `idCorrelacao` | Mapear código → tela/ação; fallback genérico para código novo |
| Escrita | `200` com mensagem e `idOperacao` | `202` com `idSolicitacao`, estado, previsão e `podeCancelar` | Não tratar aceite como liquidação; acompanhar estado |
| Posição | Bruto, aplicado, quantidade | Bruto, líquido estimado, IR/IOF, juros, datas completas, elegibilidade, data-base e idade do dado | Exibir líquido como estimativa com data-base; rotular dado defasado |
| Vencimento | Ano (`"2029"`) | Data completa | Parar de inferir data a partir do nome do título |
| Título | Mínimo, taxa, indexador | + carência, liquidez, tributação, custos, garantia, risco, elegibilidade | Comparar além da taxa bruta; não prometer garantia além da observação |
| Idempotência | Não existia | `Idempotency-Key` estável por intenção | Gerar na confirmação, reutilizar em retry; nunca uma chave por tentativa |
| Autenticação | Não documentada no case | OAuth2 com escopos por operação (premissa) e conferência de contexto do cooperado | Solicitar escopos; tratar `401/403` sem vazar recurso |
| Cancelamento | Janela 00:00–17:59, resposta genérica | Só cancela solicitação ainda não liquidada; corrida determinística; estado final na resposta | Usar `podeCancelar`/`prazoCancelamento`; tratar `409 SOLICITACAO_JA_LIQUIDADA` |

### 6.3 Checklist de homologação do consumidor

Aceite da homologação exige evidência, não só “funcionou na minha máquina”:

- [ ] Contract tests contra o OpenAPI da onda, rodando no pipeline do consumidor, incluindo envelope, tipos e códigos de erro.
- [ ] Cenários de leitura: posição com operação em carência e elegível, consolidado fechando com a soma das operações, pendente separado sem duplicar saldo, dado defasado rotulado com data-base.
- [ ] Cenários de escrita: pré-validação elegível e não elegível (`200` com motivo), aplicação aceita `202` e acompanhada até o desfecho, resgate parcial e residual abaixo do mínimo (`422`).
- [ ] Carência: resgate bloqueado com `PRODUTO_EM_CARENCIA`, data de liberação exibida e próximo passo compreensível.
- [ ] Cancelamento 17h × 17:59: cancelar pendente dentro da janela; cancelar já liquidada retorna `409` com estado final; tela não promete cancelamento garantido.
- [ ] Retry idempotente: timeout/duplo clique com a mesma chave não duplica; mesma chave com payload diferente retorna `409`.
- [ ] Autorização: conta/operação de outro cooperado retorna `403/404` sem revelar o recurso; escopo de consulta não cancela.
- [ ] Degradação: `429` com backoff, `503` com retry seguro, erro desconhecido com fallback e `idCorrelacao` visível para suporte.
- [ ] Acessibilidade da jornada: estado e erro anunciados por leitor de tela, foco visível, informação nunca só por cor.
- [ ] Suporte do canal sabe explicar estado, líquido estimado, carência e dado defasado com a mesma linguagem da API.

Critério de aceite: checklist completo com evidência registrada e nenhum defeito aberto que afete estado, valor, elegibilidade ou autorização. Defeito cosmético pode ir para o pós-go-live com prazo registrado; defeito de verdade financeira, não.

### 6.4 Coexistência e depreciação da v1

- v1 e v2 coexistem desde o piloto; a v1 não recebe evolução nova a partir da depreciação formal.
- Uso residual é medido por consumidor, rota e cooperativa, e compartilhado no lembrete de prazo e no anúncio de depreciação — ninguém é surpreendido pela própria telemetria.
- Remoção só com uso residual zerado na janela acordada ou exceção formal com dono e data; endpoints sem equivalente (posição de cliente e extratos) ficam fora até terem destino.
- Mudança de data de depreciação/remoção é comunicada com a mesma antecedência do anúncio original e registrada no changelog.

## 7. Rollout em produção

O rollout executa a GMUD aprovada da onda (seção 2): janela, piloto, expansão e rollback acontecem dentro do que foi autorizado, e desvio relevante volta para decisão registrada.

1. **Piloto por feature flag**, por cooperativa e/ou canal, começando pequeno o bastante para reverter sem trauma e representativo o bastante para provar guardrail e jornada (desenho do piloto é o `T07` do trade-off).
2. **Monitoramento por consumidor:** adoção (chamadas v2 × v1), erro por código semântico, latência, idade do dado servido, divergência de conciliação, duplicidade evitada por idempotência e contato/reclamação por tema. Painel visível para produto, operação e suporte durante a janela.
3. **Critério de expansão:** guardrails estáveis e jornada melhor no piloto, nos termos da validação — não calendário. Expandir em lotes de cooperativas/canais, repetindo o checkpoint a cada lote.
4. **Rollback ensaiado antes do go-live:** desligar a feature flag devolve o canal à v1 sem perda de solicitação já aceita na v2 — solicitação criada continua consultável e conciliável até o desfecho, mesmo com a flag desligada.
5. **Suporte e escalação na janela:** roteiro atualizado antes do piloto, plantão combinado entre back-end, operação e suporte nas primeiras janelas de liquidação, e escalação por `idCorrelacao` sem pedir ao cooperado que “tente de novo” sem registro.
6. **Pós-go-live:** leitura de adoção e guardrails em [data], decisão registrada de expandir, ajustar, pausar ou reverter, e atualização do changelog com o que de fato entrou em produção em cada onda.
