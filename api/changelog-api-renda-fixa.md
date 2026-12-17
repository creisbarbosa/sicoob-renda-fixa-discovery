# Changelog — API de Investimentos, Renda Fixa

> **Antes de ler:** Este documento lista, por versão, o que muda na API (a interface que os canais usam para falar com o sistema). Quem usa a API consulta aqui o que mudou. Termos no [glossário](../entrega/glossario.md).

> **Proposta para case, com sistema fictício.** As datas abaixo são marcos relativos por onda, com campos `[data]` a preencher no planejamento real. Nada aqui é compromisso de calendário.

Este changelog registra mudanças de contrato visíveis para quem consome a API — canais (internet banking e mobile), suporte e demais plataformas. Ele segue o formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) adaptado: entradas por versão, agrupadas em **Added** (novo), **Changed** (mudou), **Deprecated** (depreciado, ainda funciona) e **Removed** (removido), com a leitura de compatibilidade de cada mudança.

Contrato completo: [`documentacao-tecnica-api.md`](documentacao-tecnica-api.md) · [`openapi-api-renda-fixa.yaml`](openapi-api-renda-fixa.yaml) · [`swagger-api-renda-fixa.html`](swagger-api-renda-fixa.html) · [`collection-api-renda-fixa.json`](collection-api-renda-fixa.json). Guia de migração e comunicação aos consumidores: [`comunicacao-e-migracao-api.md`](comunicacao-e-migracao-api.md).

## Como este changelog é mantido

- **Quem atualiza:** quem altera o contrato (back-end de investimentos), no mesmo change que altera OpenAPI/Swagger/collection. Changelog desatualizado bloqueia a promoção para homologação.
- **O que entra:** rota nova, campo novo, campo removido ou renomeado, mudança de tipo/semântica, novo código de erro, mudança de autenticação/escopo, depreciação e remoção. Correção interna sem efeito no contrato não entra.
- **Compatibilidade declarada:** cada entrada diz se é **aditiva** (consumidor atual não quebra), **exige ação** (consumidor precisa mudar algo) ou **breaking** (quebra quem não migrar). Mudança breaking só entra em versão maior nova, nunca silenciosa dentro da v2.
- **Quando comunica:** entrada em *Unreleased* assim que a mudança é aprovada; comunicação aos consumidores na abertura da homologação da onda correspondente, com o modelo de e-mail do guia de migração. Depreciação é anunciada com janela de coexistência e data-alvo `[data]` antes de qualquer remoção.
- **Versionamento:** a versão no caminho (`/api/v2`) muda só para mudança incompatível. Dentro da v2, evolução é aditiva: campo novo é opcional para leitura, código de erro novo pode aparecer e deve ser tratado com fallback genérico pelo consumidor.

---

## [Unreleased]

Mudanças aprovadas e ainda sem onda de homologação aberta entram aqui, com a onda prevista. Hoje: nenhuma além da v2 abaixo.

## [v2] — Onda 1 a 3 · homologação a partir de `[data]`, produção por onda

A v2 preserva os recursos do case e versiona sem renomear o que já existe, com duas exceções declaradas abaixo: a normalização de acentos no caminho e o cancelamento, que passa a ser da solicitação (`operacoes/{idOperacao}/cancelar` → `solicitacoes/{idSolicitacao}/cancelamento`) e **exige ação do consumidor**. O que muda de verdade é o comportamento: estado acompanhável, posição completa com data-base, erro semântico e idempotência. Origem de cada campo (o que já existe nas tabelas, o que é derivado, fonte externa ou persistência nova) está na [matriz de origem dos dados](documentacao-tecnica-api.md#9-origem-dos-dados-e-faseamento).

### Revisão da proposta — fechamento das lacunas dos diagramas de sequência

A v2 ainda é uma proposta, sem versão publicada nem consumidor na v2, então estas mudanças são de desenho, e não quebram ninguém. Elas fecharam pontos que os diagramas de sequência (`handoff/documentos-backend.md`, seção 3) deixaram em aberto:

- **Id no caminho (exige ação de quem leia a proposta anterior):** cancelamento e linha do tempo passam a usar `idSolicitacao`: `POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento` e `GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo`. As rotas foram **movidas**, e não duplicadas, e as operações do contrato continuam 11. O `idOperacao` segue nas respostas quando já existir e em `GET /api/v2/operacoes/{idOperacao}/detalhes`. O corpo do cancelamento deixa de ter `idSolicitacao` (está no caminho).
- **Estado da aplicação liquidada (correção de exemplo):** o `409 SOLICITACAO_JA_LIQUIDADA` de uma aplicação traz `LIQUIDADA_PENDENTE_POSICAO` (ou `ATIVA`, se já posicionada), conforme a máquina de estados da aplicação. `LIQUIDADA` fica para o resgate.
- **`Retry-After` (aditiva):** o cabeçalho acompanha a resposta `429`; o limite é o `P14`, ainda sem valor confirmado.
- **Plano B (aditiva, código proposto):** sem movimento correspondente depois da janela, a solicitação segue em `FALHOU`, sem estado novo, com `MOVIMENTO_NAO_CONFIRMADO` (proposto) em `mensagens[]` e alerta operacional.
- **Prévia de resgate em carência:** o `200` com `elegivel: false` traz `PRODUTO_EM_CARENCIA` (com `dataLiberacao`) em `mensagens[]`, o mesmo código do `409` da tentativa de resgate.
- **Cache condicional (aditiva):** `ETag` nas respostas de posição, detalhe e movimentações, e `304 Not Modified`, sem corpo, quando o `If-None-Match` coincide com o `ETag` atual (derivado de `dataBase` e conteúdo, sem algoritmo prometido).
- **`PRODUTO_INVALIDO` (aditiva):** `400` para título inexistente na pré-validação, agora também no OpenAPI e na matriz de erros.
- **`versaoRegra` (aditiva):** campo na resposta de `titulos/disponiveis` e nas pré-validações de aplicação e resgate, para a prévia usar a mesma versão de regra do catálogo (valor de exemplo `VR_EXEMPLO_001`, ilustrativo).
- **`estadoPosicao` (aditiva):** a posição passa a expor o estado da posição exibida (`SEM_POSICAO_FINAL`, `EM_CONCILIACAO`, `ATUALIZADA`, `DESATUALIZADA`, `DIVERGENTE`, `INDISPONIVEL` e os estados de pendência), eixo distinto de `situacaoDataFreshness`, que mede só a idade do dado.
- **Histórico com filtros completos (aditiva):** `movimentacoes` aceita `produto`, `tipo`, `idOperacao`, `estado`, `dataInicio` e `dataFim` (período máximo de 24 meses), ecoa `filtrosAplicados` e traz `dataBase`, `idadeDadoSegundos` e `situacaoDataFreshness` na resposta.
- **Prévia de aplicação abaixo do mínimo (correção de exemplo):** continua `200` com `elegivel: false` e `ABAIXO_DO_MINIMO` em `mensagens[]`, agora com `valorMinimo` e `valorFaltante` em `resultado`; `422` fica para a tentativa de aplicar. As prévias trazem `regraTributariaId` nos exemplos.
- **`LIQUIDADA` em `estadoAtual` (correção de enum):** a linha do tempo de um resgate liquidado expõe `estadoAtual: LIQUIDADA`, como a máquina do resgate já previa.
- **Permanece em aberto:** o escopo do token do suporte, como premissa a validar com segurança.

### Added — novo, exige adoção para colher o valor

- `GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` — estados e eventos da solicitação (e da operação que ela cria ou altera), com previsão vigente em cada transição.
- `GET /api/v2/solicitacoes/{idSolicitacao}` — consulta do estado de uma solicitação de aplicação, resgate ou cancelamento.
- `POST /api/v2/titulos/aplicar/pre-validacao` e `POST /api/v2/titulos/resgatar/pre-validacao` — elegibilidade, líquido estimado, carência e previsão antes de confirmar; `elegivel: false` retorna `200` com motivo, não é erro.
- Campos de posição e detalhe: `valorLiquidoEstimado`, `irEstimado`, `iofEstimado`, `jurosAcumulados`, `dataVencimento` e `dataFimCarencia` completas, `elegivelResgate`, `motivoNaoElegivel`, `dataLiberacaoResgate`, `dataBase`, `idadeDadoSegundos` e `situacaoDataFreshness` (data freshness: há quanto tempo o dado foi atualizado).
- `solicitacoesPendentes` na posição da conta — solicitação aceita aparece separada, nunca somada ao consolidado como se já fosse saldo liquidado.
- Campos de título: `emissor`, `prazoMeses`, `carenciaMeses`, `liquidezAposCarencia`, `tributacao`, `custos`, `garantia`, `riscoResumo`, `janelaLiquidacao`, `elegivel` e `motivoNaoElegivel` por contexto do cooperado.
- `regraTributariaId` no título e no lote — identifica a regra tributária pela data de emissão/integralização, para que lotes do mesmo produto sob leis diferentes convivam na mesma posição sem recálculo retroativo (parâmetro `P17`; valores nos exemplos são ilustrativos). **Aditiva:** consumidor atual não quebra.
- Solicitação identificável nas escritas: `idSolicitacao`, `estado`, `previsaoLiquidacao`, `podeCancelar` e `prazoCancelamento` na resposta de aplicar, resgatar e cancelar.
- Histórico consolidado por conta com filtros, paginação por cursor, `idMovimentacao` estável e vínculo com a solicitação.
- Códigos de erro semânticos com `proximoPasso` e `podeTentarNovamente` (ex.: `PRODUTO_EM_CARENCIA`, `SOLICITACAO_JA_LIQUIDADA`, `SALDO_INSUFICIENTE`, `CHAVE_IDEMPOTENCIA_REUTILIZADA`), substituindo o `ERRO_GENERICO` como resposta padrão.

### Changed — mudou, exige ação do consumidor

- **Envelope único** `{mensagens, resultado}` em sucesso e erro. Na v1, a resposta era o objeto ou a lista direto, e o erro era `{codigo, mensagem}`. Consumidor precisa desembrulhar `resultado` e ler o motivo em `mensagens[]`, com `codigo` sempre string semântica.
- **Escrita retorna `202 Accepted`** com a solicitação em estado pendente, em vez de `200` com mensagem de sucesso. Aceite não é liquidação: o canal acompanha o estado até o desfecho.
- **`Idempotency-Key` obrigatória** em aplicar, resgatar e cancelar, estável por intenção: retry da mesma intenção reutiliza a mesma chave; mesma chave com payload diferente retorna `409`.
- **Contexto do cooperado no corpo** (`idCliente`, `numCooperativa`, `numConta`) em títulos disponíveis, pré-validações, aplicar, resgatar e cancelar, conferido contra a identidade autenticada. Divergência retorna `403` sem revelar o recurso. Na v1, aplicar só pedia `idTitulo` e `valor`; resgatar, `idOperacao` e `valorSolicitado` (na v2, o campo é `valor`).
- **Normalização de caminho:** `posição` → `posicao`, `movimentações` → `movimentacoes`, `títulos/disponíveis` → `titulos/disponiveis` e `operacoes/{idOperacao}/cancelar` → `solicitacoes/{idSolicitacao}/cancelamento` (o cancelamento passa a ser da solicitação, que nasce no aceite com `idSolicitacao`). O caminho muda e o consumidor precisa apontar para o novo e guardar o `idSolicitacao` devolvido no `202`.
- **Matriz HTTP completa:** `400/401/403/404/409/422/429/503` com código semântico, em vez de `400 ERRO_GENERICO` para quase tudo. Consumidor trata `429` com backoff e `503` com retry idempotente.
- **Autenticação e escopos (premissa a validar):** OAuth2 com escopos `investimentos_consulta`, `investimentos_aplicacao` e `investimentos_resgate`; cancelamento exige escopo de escrita conforme o tipo da solicitação, nunca só consulta.

### Deprecated — depreciado, ainda funciona na janela de coexistência

- **Cancelamento de pendentes anteriores ao corte (proposta; dono: arquitetura e produto):** quem só tem o `idOperacao` e uma solicitação pendente criada antes do corte não tem `idSolicitacao` na v2. A regra proposta é que esses pendentes sigam cancelando pela v1 durante a coexistência; a v2 cobre só as solicitações criadas nela.
- **Toda a v1** entra em depreciação formal quando a v2 abrir em produção para o piloto: continua operando, sem evolução nova, com uso residual medido por consumidor e rota.
- `ERRO_GENERICO` como resposta padrão: permanece só como último recurso, sempre com correlação e alerta operacional.
- Leitura de posição só com valor bruto e vencimento como ano: substituída pela posição completa da v2; a v1 mantém o comportamento até a remoção.

### Removed — removido

- Nada é removido na abertura da v2. Remoção da v1 só depois da janela de coexistência, com uso residual zerado ou exceção formal registrada, e anúncio prévio com data `[data]` neste changelog e por e-mail aos consumidores.

### Sem equivalente na v2 neste trimestre

- `GET /api/v1/clientes/{idCliente}/posição`, `POST /api/v1/extratos/anual` e `POST /api/v1/extratos/mensal` **não têm equivalente na v2** nesta proposta. Continuam na v1, fora da depreciação acima, até existir substituto ou decisão explícita de descontinuação comunicada à parte. Consumidor desses endpoints não deve ser forçado a migrar sem destino.

---

## [v1] — contrato do case (linha de base)

Contrato documentado nos materiais do case, usado como ponto de partida da v2: detalhes da operação, posição da conta e do cliente, movimentações por operação, aplicar, resgatar, títulos disponíveis, extratos anual/mensal e cancelamento entre 00:00 e 17:59. Limites conhecidos que motivaram a v2: posição só com valor bruto, vencimento apenas como ano, histórico fragmentado por operação, erro genérico e ausência de estado acompanhável entre a solicitação e a liquidação.
