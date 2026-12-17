# Documentação técnica da API

> **Antes de ler:** Este documento é para o time de desenvolvimento. Diz como a API deve se comportar para sustentar a solução e de onde vem cada dado. Quem não é da área técnica pode ler só a introdução. Termos no [glossário](../entrega/glossario.md).

## Posição confiável e acompanhável de renda fixa

Documento de handoff para desenvolvimento. Define como a API deve se comportar para sustentar a solução priorizada sem repetir a justificativa de produto.

> **Proposta para case, com sistema fictício.** Este contrato não é vigente e não é executável contra produção. Os servidores de exemplo são fictícios (`https://api.exemplo.siscoop.local` e `https://sandbox.exemplo.siscoop.local`), assim como a URL de token (`https://auth.exemplo.siscoop.local/oauth2/token`). Na página do Swagger, o Try-it-out está desabilitado. Nomes, escopos e premissas devem ser validados com arquitetura, segurança, compliance e donos do core antes de virar contrato definitivo.

Arquivos relacionados:

- contrato: [`openapi-api-renda-fixa.yaml`](openapi-api-renda-fixa.yaml) e leitura em [`swagger-api-renda-fixa.html`](swagger-api-renda-fixa.html) (spec embutida idêntica à do YAML);
- collection de exemplo: [`collection-api-renda-fixa.json`](collection-api-renda-fixa.json);
- changelog do contrato: [`changelog-api-renda-fixa.md`](changelog-api-renda-fixa.md);
- comunicação, migração e rollout para consumidores: [`comunicacao-e-migracao-api.md`](comunicacao-e-migracao-api.md);
- decisão e restrições: [`restricoes-solucao-priorizada.md`](../solucao/restricoes-solucao-priorizada.md);
- fluxo: [`fluxograma-solucao.md`](../solucao/fluxograma-solucao.md);
- validação: [`validacao-solucao.md`](../solucao/validacao-solucao.md).

---

## 1. Princípios do contrato

1. **Estado sempre consultável:** aplicação, resgate e cancelamento têm identificador, estado e linha do tempo. Aceite não é liquidação.
2. **Número com contexto:** valor financeiro vem com moeda, data-base e natureza — bruto, líquido estimado ou efetivado.
3. **Erro acionável:** código semântico estável, mensagem, próximo passo, possibilidade de tentar novamente e correlação.
4. **Idempotência:** repetir a mesma intenção não duplica movimentação.
5. **Autorização forte:** cooperado só acessa conta/operação própria ou autorizada; divergência de contexto não revela o recurso.
6. **Compatibilidade:** evolução versionada em `/api/v2`, preservando os recursos do case, sem renomear, exceto o cancelamento, que passa a ser da solicitação (exige ação do consumidor).
7. **Observabilidade:** correlação ponta a ponta entre canal, API, core, liquidação e suporte.
8. **Data freshness explícita:** data freshness — há quanto tempo o dado foi atualizado — aparece em posição, títulos e operação, com data-base e idade/defasagem do dado (data age/lag).

---

## 2. Contrato canônico

Base: `/api/v2`. São 11 operações: os recursos do case preservados, sem renomear (exceto o cancelamento, que passa a ser da solicitação e exige ação do consumidor), mais quatro rotas novas (linha do tempo da solicitação, duas pré-validações e consulta de solicitação), marcadas na tabela.

| Método | Endpoint | Escopo (premissa) | Finalidade |
|---|---|---|---|
| `POST` | `/api/v2/titulos/disponiveis` | `investimentos_consulta` | Listar RDC, LCI e LCA com regra, informação mínima e elegibilidade |
| `GET` | `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao` | `investimentos_consulta` | Posição consolidada e operações |
| `GET` | `/api/v2/operacoes/{idOperacao}/detalhes` | `investimentos_consulta` | Detalhe completo da operação/lote |
| `GET` | `/api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` | `investimentos_consulta` | **Nova.** Estados e eventos da solicitação |
| `GET` | `/api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes` | `investimentos_consulta` | Histórico consolidado com filtros e paginação |
| `POST` | `/api/v2/titulos/aplicar/pre-validacao` | `investimentos_aplicacao` | **Nova.** Validar aplicação antes da confirmação |
| `POST` | `/api/v2/titulos/aplicar` | `investimentos_aplicacao` | Criar solicitação de aplicação |
| `POST` | `/api/v2/titulos/resgatar/pre-validacao` | `investimentos_resgate` | **Nova.** Validar elegibilidade e líquido estimado |
| `POST` | `/api/v2/titulos/resgatar` | `investimentos_resgate` | Criar solicitação de resgate |
| `POST` | `/api/v2/solicitacoes/{idSolicitacao}/cancelamento` | escrita, conforme o tipo | Cancelar solicitação pendente |
| `GET` | `/api/v2/solicitacoes/{idSolicitacao}` | `investimentos_consulta` | **Nova.** Consultar estado da solicitação |

### Por que `titulos/disponiveis` é POST com corpo

O case já define essa consulta como POST com `idCliente`; a proposta mantém método e campo, sem renomear o recurso. O corpo obrigatório passa a ser `{idCliente, numCooperativa, numConta}`: o acréscimo de cooperativa e conta é o que torna `elegivel` explicável, porque disponibilidade, valor mínimo e elegibilidade podem variar por cooperativa e por conta. Sem esse contexto, a API só poderia listar um catálogo genérico — e o cooperado descobriria a inelegibilidade no erro, que é justamente a dor que a solução ataca. Não é uma listagem pública: é uma consulta sobre o contexto do cooperado, e por isso POST com corpo, não GET com parâmetros na URL.

Pelo mesmo motivo, aplicação, pré-validações, resgate e cancelamento carregam `idCliente`, `numCooperativa` e `numConta` no corpo: é o contexto que o servidor confere contra a identidade autenticada (seção 3).

### Evolução a partir da API do case

| No case | Problema | Evolução proposta |
|---|---|---|
| Posição com bruto | Falta líquido, datas, estado e data-base | Posição completa por operação e consolidada, com data freshness |
| Detalhe com ano de vencimento | Planejamento impossível | Datas completas e elegibilidade com motivo e data de liberação |
| Movimentações por operação | Histórico fragmentado | Histórico consolidado por conta, com cursor |
| Títulos com poucos atributos | Escolha só por taxa | Título com carência, liquidez, custo, risco, garantia e elegibilidade |
| `ERRO_GENERICO` | Sem diagnóstico | Erro semântico com próximo passo |
| Sucesso com mensagem | Sem estado acompanhável | Solicitação identificável, linha do tempo e `podeCancelar`/`prazoCancelamento` |

---

## 3. Autenticação, identidade e autorização (premissa a validar)

O modelo abaixo é **premissa declarada**, a validar com segurança e arquitetura; não consta dos materiais do case.

- **Aplicação cliente:** OAuth2 `client_credentials` identifica a aplicação (`client_id`, com mTLS como premissa a validar). Isso autentica *quem chama*, não *de quem é o dinheiro*.
- **Cooperado:** a identidade do cooperado vem do contexto autenticado do canal/token do usuário final, vinculado a cooperativa e conta. É esse contexto — não um campo do corpo — que autoriza o acesso.
- **Conferência de contexto:** o servidor valida que `idCliente`, `numCooperativa` e `numConta` (no corpo ou no caminho) pertencem ao contexto autenticado. Se divergirem, responde `403 SEM_PERMISSAO`, sem confirmar se a conta ou a operação existe para outra pessoa (anti-enumeração). Operação ou solicitação de outro cooperado segue a mesma regra: `403`/`404` sem detalhe.
- **Escopos (premissa):** `investimentos_consulta` para leitura, `investimentos_aplicacao` para pré-validar/aplicar e `investimentos_resgate` para pré-validar/resgatar.
- **Cancelamento:** usa o escopo de escrita conforme o tipo da solicitação cancelada — `investimentos_aplicacao` para cancelar aplicação, `investimentos_resgate` para cancelar resgate. Escopo só de consulta nunca cancela.

---

## 4. Envelope único, headers e convenções

Sucesso e erro usam o mesmo envelope. Não há envelope alternativo.

```json
{
  "mensagens": [
    { "codigo": "SOLICITACAO_ACEITA", "mensagem": "Aplicação aceita e pendente de liquidação.", "idCorrelacao": "corr_exemplo_001" }
  ],
  "resultado": { }
}
```

Em erro, `resultado` é `null` e o motivo vai em `mensagens[]`, com `codigo` **sempre string semântica** (nunca código numérico duplicado):

```json
{
  "mensagens": [
    {
      "codigo": "PRODUTO_EM_CARENCIA",
      "mensagem": "Este investimento ainda está em carência e não pode ser resgatado agora.",
      "proximoPasso": "AGUARDAR_DATA_LIBERACAO",
      "podeTentarNovamente": false,
      "dataLiberacao": "2027-01-06",
      "idCorrelacao": "corr_exemplo_001"
    }
  ],
  "resultado": null
}
```

Única exceção ao `resultado: null`: no conflito de cancelamento (seção 7), `resultado` traz o estado final da solicitação, para o canal encerrar a corrida sem uma nova consulta. A mensagem também repete `estadoFinal`, `podeCancelar` e `prazoCancelamento`.

Nas pré-validações, `elegivel: false` é resultado esperado, não erro de HTTP: retorna `200`, com o motivo em `mensagens[]` e os campos de cálculo nulos. Erro de pedido, autenticação, autorização ou regra na escrita usa o envelope de erro com o HTTP correspondente (seção 6).

| Header | Uso |
|---|---|
| `Authorization: Bearer <token>` | Token da aplicação/canal, com o escopo da operação |
| `X-Correlation-Id` | Correlação entre canal, API, core e suporte; se ausente, o servidor gera e devolve em `idCorrelacao` |
| `Idempotency-Key` | Obrigatório em `POST` de aplicação, resgate e cancelamento; estável por intenção (seção 8) |
| `Accept-Language: pt-BR` | Mensagens localizadas, sem mudar códigos |
| `If-None-Match` / `ETag` | Cache condicional nas consultas de posição, detalhe e movimentações: a resposta traz `ETag` e, se o `If-None-Match` coincidir com o atual, a API devolve `304` sem corpo (seção 8) |
| `Retry-After` | Na resposta `429`: segundos até a próxima tentativa; o limite é o `P14`, ainda sem valor confirmado |

Convenções: datas em ISO 8601 com fuso; valores monetários como número decimal com `moeda: "BRL"`; percentuais como decimal (`1.00` = 100% do indexador; `0.2667` = 26,67%); IDs opacos; listas com paginação por cursor. Os exemplos deste documento e da collection usam valores fictícios e aritmética fechada, conferível à mão.

---

## 5. Exemplos de contrato

### 5.1 Títulos disponíveis

`POST /api/v2/titulos/disponiveis`

```json
{ "idCliente": "cli_exemplo_001", "numCooperativa": 5001, "numConta": 10011 }
```

Resposta `200` (um título elegível e um não elegível para este contexto; datas estimadas se a aplicação ocorrer na data-base — as definitivas vêm na pré-validação):

```json
{
  "mensagens": [{ "codigo": "OPERACAO_CONCLUIDA", "mensagem": "Consulta realizada com sucesso.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "dataBase": "2026-12-14T10:28:00-03:00",
    "idadeDadoSegundos": 120,
    "situacaoDataFreshness": "DEFASADO",
    "titulos": [
      {
        "idTitulo": "42", "tipo": "RDC", "nome": "RDC Pós-fixado",
        "emissor": "Cooperativa singular (exemplo)",
        "valorMinimo": 1000.00, "moeda": "BRL",
        "indexador": "CDI", "percentualIndexador": 1.00, "taxaBrutaAnual": null,
        "prazoMeses": 36, "carenciaMeses": 12,
        "dataVencimentoEstimada": "2029-12-14", "dataFimCarenciaEstimada": "2027-12-14",
        "liquidezAposCarencia": true,
        "tributacao": "IR_REGRESSIVO_E_IOF_SE_APLICAVEL", "regraTributariaId": "RT_EXEMPLO_RDC_REGRESSIVA", "versaoRegra": "VR_EXEMPLO_001", "custos": [],
        "garantia": { "tipo": "FGCOOP", "limite": 250000.00,
          "observacao": "Premissa a validar: cobertura conforme regulamento do FGCoop e elegibilidade do instrumento, por CPF/CNPJ e por instituição. Não é promessa de cobertura integral." },
        "riscoResumo": "Risco de crédito da cooperativa emissora, observada a garantia aplicável.",
        "janelaLiquidacao": "ATE_17H_DIA_UTIL",
        "elegivel": true, "motivoNaoElegivel": null
      },
      {
        "idTitulo": "77", "tipo": "LCI", "nome": "LCI Pós-fixada",
        "emissor": "Cooperativa singular (exemplo)",
        "valorMinimo": 1000.00, "moeda": "BRL",
        "indexador": "CDI", "percentualIndexador": 0.90, "taxaBrutaAnual": null,
        "prazoMeses": 24, "carenciaMeses": 12,
        "dataVencimentoEstimada": "2028-12-14", "dataFimCarenciaEstimada": "2027-12-14",
        "liquidezAposCarencia": true,
        "tributacao": "ISENTO_IR_PF_SE_APLICAVEL", "regraTributariaId": "RT_EXEMPLO_LCI_EMISSAO_ATE_2026", "versaoRegra": "VR_EXEMPLO_001", "custos": [],
        "garantia": { "tipo": "FGCOOP", "limite": 250000.00,
          "observacao": "Premissa a validar: cobertura conforme regulamento do FGCoop e elegibilidade do instrumento, por CPF/CNPJ e por instituição. Não é promessa de cobertura integral." },
        "riscoResumo": "Risco de crédito da cooperativa emissora, observada a garantia aplicável.",
        "janelaLiquidacao": "ATE_17H_DIA_UTIL",
        "elegivel": false, "motivoNaoElegivel": "TITULO_INDISPONIVEL_NA_COOPERATIVA"
      }
    ]
  }
}
```

### 5.2 Posição consolidada

`GET /api/v2/cooperativas/5001/contas/10011/posicao`

O resumo é a soma das operações listadas: aplicado 1.500 + 1.000 = 2.500; bruto 1.900 + 1.100 = 3.000; líquido estimado 1.820 + 1.100 = 2.920. A solicitação pendente aparece separada e **não** entra no resumo, para não duplicar saldo.

```json
{
  "mensagens": [{ "codigo": "OPERACAO_CONCLUIDA", "mensagem": "Consulta realizada com sucesso.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "numCooperativa": 5001, "numConta": 10011,
    "dataBase": "2026-12-14T10:28:00-03:00", "idadeDadoSegundos": 120,
    "situacaoDataFreshness": "DEFASADO", "estadoPosicao": "DESATUALIZADA",
    "resumo": { "valorAplicado": 2500.00, "valorBrutoAtual": 3000.00, "valorLiquidoEstimado": 2920.00, "moeda": "BRL" },
    "operacoes": [
      {
        "idOperacao": "op_01JXYZ", "idTitulo": "42", "tipo": "RDC", "nome": "RDC Pós-fixado", "estado": "ATIVA",
        "valorAplicado": 1500.00, "valorBrutoAtual": 1900.00, "jurosAcumulados": 400.00,
        "irEstimado": 80.00, "iofEstimado": 0.00, "valorLiquidoEstimado": 1820.00,
        "regraTributariaId": "RT_EXEMPLO_RDC_REGRESSIVA", "rentabilidadeBrutaPeriodo": 0.2667,
        "dataAplicacao": "2025-01-06T16:40:00-03:00", "dataVencimento": "2028-01-06", "dataFimCarencia": "2027-01-06",
        "elegivelResgate": false, "motivoNaoElegivel": "PRODUTO_EM_CARENCIA", "dataLiberacaoResgate": "2027-01-06",
        "dataBase": "2026-12-14T10:28:00-03:00", "idadeDadoSegundos": 120
      },
      {
        "idOperacao": "op_02KABC", "idTitulo": "77", "tipo": "LCI", "nome": "LCI Pós-fixada", "estado": "ATIVA",
        "valorAplicado": 1000.00, "valorBrutoAtual": 1100.00, "jurosAcumulados": 100.00,
        "irEstimado": 0.00, "iofEstimado": 0.00, "valorLiquidoEstimado": 1100.00,
        "regraTributariaId": "RT_EXEMPLO_LCI_EMISSAO_ATE_2026", "rentabilidadeBrutaPeriodo": 0.10,
        "dataAplicacao": "2025-06-02T15:10:00-03:00", "dataVencimento": "2027-06-02", "dataFimCarencia": "2026-06-02",
        "elegivelResgate": true, "motivoNaoElegivel": null, "dataLiberacaoResgate": null,
        "dataBase": "2026-12-14T10:28:00-03:00", "idadeDadoSegundos": 120
      }
    ],
    "solicitacoesPendentes": [
      { "idSolicitacao": "sol_01JABC", "idOperacao": null, "tipo": "APLICACAO",
        "estado": "ACEITA_PENDENTE_LIQUIDACAO", "valor": 1000.00, "moeda": "BRL",
        "previsaoLiquidacao": "2026-12-14T17:00:00-03:00",
        "prazoCancelamento": "2026-12-14T17:59:00-03:00", "podeCancelar": true }
    ]
  }
}
```

Em cada operação: juros = bruto − aplicado (1.900 − 1.500 = 400; 1.100 − 1.000 = 100) e líquido estimado = bruto − IR − IOF (1.900 − 80 − 0 = 1.820; 1.100 − 0 − 0 = 1.100). Elegibilidade é eixo separado do estado: a operação está `ATIVA` e, ao mesmo tempo, não elegível a resgate por carência — não existe estado que misture os dois.

### 5.3 Detalhe, linha do tempo e movimentações

`GET /api/v2/operacoes/op_01JXYZ/detalhes` retorna a operação acima, no mesmo envelope. A linha do tempo é da solicitação: `GET /api/v2/solicitacoes/sol_01JABC/linha-do-tempo` (o `idSolicitacao` nasce no aceite; o `idOperacao` aparece quando a operação existe). Os horários e a data de ativação são ilustrativos:

```json
{
  "mensagens": [{ "codigo": "OPERACAO_CONCLUIDA", "mensagem": "Consulta realizada com sucesso.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "idSolicitacao": "sol_01JABC", "idOperacao": "op_03LMNO", "tipo": "APLICACAO",
    "estadoAtual": "ATIVA", "podeCancelar": false, "prazoCancelamento": null,
    "eventos": [
      { "estado": "SOLICITADA", "dataHora": "2026-12-14T16:50:00-03:00", "previsaoLiquidacao": "2026-12-14T17:00:00-03:00", "descricao": "Aplicação solicitada." },
      { "estado": "ACEITA_PENDENTE_LIQUIDACAO", "dataHora": "2026-12-14T16:50:05-03:00", "previsaoLiquidacao": "2026-12-14T17:00:00-03:00", "descricao": "Aceita e pendente de liquidação." },
      { "estado": "LIQUIDADA_PENDENTE_POSICAO", "dataHora": "2026-12-14T16:58:00-03:00", "previsaoLiquidacao": null, "descricao": "Liquidada; a posição ainda será atualizada." },
      { "estado": "ATIVA", "dataHora": "2026-12-15T10:30:00-03:00", "previsaoLiquidacao": null, "descricao": "Ativa na posição, conciliada (horário ilustrativo)." }
    ]
  }
}
```

`GET /api/v2/cooperativas/5001/contas/10011/movimentacoes?tipo=RESGATE&limite=50` — líquido = bruto − IR − IOF − custos (1.200 − 30 − 0 − 0 = 1.170):

```json
{
  "mensagens": [{ "codigo": "OPERACAO_CONCLUIDA", "mensagem": "Consulta realizada com sucesso.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "dataBase": "2026-12-14T10:28:00-03:00", "idadeDadoSegundos": 120, "situacaoDataFreshness": "DEFASADO",
    "filtrosAplicados": { "produto": null, "tipo": "RESGATE", "idOperacao": null, "estado": null, "dataInicio": null, "dataFim": null },
    "itens": [
      { "idMovimentacao": "mov_01JDEF", "idOperacao": "op_02KABC", "idSolicitacao": "sol_01JGHI",
        "tipo": "RESGATE", "estado": "LIQUIDADA",
        "dataSolicitacao": "2026-12-10T09:15:00-03:00", "dataLiquidacao": "2026-12-10T16:40:00-03:00",
        "valorBruto": 1200.00, "ir": 30.00, "iof": 0.00, "custos": 0.00, "valorLiquido": 1170.00, "moeda": "BRL" }
    ],
    "proximoCursor": null
  }
}
```

### 5.4 Pré-validação e aplicação

`POST /api/v2/titulos/aplicar/pre-validacao` e `POST /api/v2/titulos/aplicar` recebem o mesmo corpo:

```json
{ "idCliente": "cli_exemplo_001", "numCooperativa": 5001, "numConta": 10011, "idTitulo": "42", "valor": 1000.00 }
```

Pré-validação `200`, cenário de aplicação em 14/12/2026 no título de prazo de 36 meses e carência de 12 meses:

```json
{
  "mensagens": [{ "codigo": "OPERACAO_CONCLUIDA", "mensagem": "Consulta realizada com sucesso.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "elegivel": true, "valor": 1000.00, "valorMinimo": 1000.00, "valorFaltante": 0.00, "moeda": "BRL",
    "previsaoLiquidacao": "2026-12-14T17:00:00-03:00",
    "prazoCancelamento": "2026-12-14T17:59:00-03:00",
    "dataFimCarencia": "2027-12-14", "dataVencimento": "2029-12-14", "regraTributariaId": "RT_EXEMPLO_RDC_REGRESSIVA", "versaoRegra": "VR_EXEMPLO_001",
    "avisos": [{ "codigo": "CARENCIA_ATE_DATA", "mensagem": "Resgate disponível somente após o fim da carência, conforme regra do título." }]
  }
}
```

Aplicação `202 Accepted` — aceita às 16:50, pendente de liquidação, cancelável até as 17:59 se ainda não liquidada (seção 7). `202` não finge conclusão:

```json
{
  "mensagens": [{ "codigo": "SOLICITACAO_ACEITA", "mensagem": "Aplicação aceita e pendente de liquidação.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "idSolicitacao": "sol_01JABC", "idOperacao": null, "tipo": "APLICACAO",
    "estado": "ACEITA_PENDENTE_LIQUIDACAO", "valor": 1000.00, "moeda": "BRL",
    "dataHoraSolicitacao": "2026-12-14T16:50:00-03:00", "dataHoraAtualizacao": "2026-12-14T16:50:05-03:00",
    "previsaoLiquidacao": "2026-12-14T17:00:00-03:00",
    "prazoCancelamento": "2026-12-14T17:59:00-03:00", "podeCancelar": true,
    "idCorrelacao": "corr_exemplo_001"
  }
}
```

### 5.5 Pré-validação e resgate

`POST /api/v2/titulos/resgatar/pre-validacao` e `POST /api/v2/titulos/resgatar` recebem:

```json
{ "idCliente": "cli_exemplo_001", "numCooperativa": 5001, "numConta": 10011, "idOperacao": "op_02KABC", "valor": 500.00 }
```

`valor` é o bruto solicitado; o líquido estimado vem na pré-validação. Quando elegível, a pré-validação traz bruto, IR, IOF, custos, líquido estimado (= bruto − IR − IOF − custos), data-base do cálculo, previsão de liquidação e prazo de cancelamento. Quando não elegível — por exemplo, a operação `op_01JXYZ`, em carência até 06/01/2027 — retorna `200` com `elegivel: false` e, em `mensagens[]`, o mesmo código `PRODUTO_EM_CARENCIA` (com `dataLiberacao: "2027-01-06"`, `proximoPasso: AGUARDAR_DATA_LIBERACAO` e `podeTentarNovamente: false`); a tentativa de resgate nesse estado retorna `409` com o mesmo código no envelope da seção 4, e nenhuma solicitação é criada. As duas prévias (aplicação e resgate) trazem `regraTributariaId` (a regra aplicada no cálculo) e `versaoRegra`, a mesma versão de regra que o catálogo mostrou (exemplo `VR_EXEMPLO_001`, ilustrativo). Na prévia de aplicação não elegível por mínimo, a resposta continua `200` com `elegivel: false`, código `ABAIXO_DO_MINIMO` em `mensagens[]` e `valor`, `valorMinimo` e `valorFaltante` em `resultado` — `422` é a resposta da tentativa de aplicar, não da prévia.

Resgate aceito `202`:

```json
{
  "mensagens": [{ "codigo": "SOLICITACAO_ACEITA", "mensagem": "Resgate aceito e pendente de liquidação.", "idCorrelacao": "corr_exemplo_001" }],
  "resultado": {
    "idSolicitacao": "sol_02KDEF", "idOperacao": "op_02KABC", "tipo": "RESGATE",
    "estado": "ACEITA_PENDENTE_LIQUIDACAO", "valor": 500.00, "moeda": "BRL",
    "dataHoraSolicitacao": "2026-12-14T11:05:00-03:00", "dataHoraAtualizacao": "2026-12-14T11:05:04-03:00",
    "previsaoLiquidacao": "2026-12-14T17:00:00-03:00",
    "prazoCancelamento": "2026-12-14T17:59:00-03:00", "podeCancelar": true,
    "idCorrelacao": "corr_exemplo_001"
  }
}
```

### 5.6 Cancelamento e consulta de solicitação

`POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento`, com `Idempotency-Key` e corpo de contexto. A solicitação a cancelar é a do caminho: o `idSolicitacao` nasce no aceite (`202`), enquanto o `idOperacao` só existe depois da liquidação; por isso o cancelamento e a linha do tempo usam o `idSolicitacao`.

```json
{ "idCliente": "cli_exemplo_001", "numCooperativa": 5001, "numConta": 10011 }
```

Os dois desfechos da corrida estão na seção 7. `GET /api/v2/solicitacoes/sol_01JABC` retorna a solicitação no mesmo formato do aceite, com estado, `podeCancelar` e `prazoCancelamento` atuais.

---

## 6. Matriz HTTP e códigos

Todas as operações podem retornar `400`, `401`, `403`, `429` e `503`; as demais linhas valem onde aplicável, conforme o OpenAPI de cada operação.

| HTTP | Quando | Códigos de exemplo |
|---:|---|---|
| 200 | Consulta, pré-validação (inclusive `elegivel: false`) e cancelamento efetivado | `OPERACAO_CONCLUIDA`, `CANCELAMENTO_EFETIVADO` |
| 202 | Aplicação/resgate aceitos e pendentes de liquidação | `SOLICITACAO_ACEITA` |
| 304 | `If-None-Match` coincide com o `ETag` atual (consultas de posição, detalhe e movimentações) | sem corpo |
| 400 | Pedido malformado, campo inválido ou título inexistente na pré-validação | `VALOR_INVALIDO`, `CAMPO_OBRIGATORIO_AUSENTE`, `PRODUTO_INVALIDO` |
| 401 | Token ausente, inválido ou expirado | `NAO_AUTENTICADO` |
| 403 | Contexto divergente ou escopo insuficiente, sem revelar o recurso | `SEM_PERMISSAO` |
| 404 | Título, conta, operação ou solicitação não encontrados ou não reveláveis | `RECURSO_NAO_ENCONTRADO` |
| 409 | Estado, carência, janela ou idempotência impedem agora | `PRODUTO_EM_CARENCIA`, `SOLICITACAO_JA_LIQUIDADA`, `FORA_DA_JANELA`, `ESTADO_INCOMPATIVEL`, `CHAVE_IDEMPOTENCIA_REUTILIZADA` |
| 422 | Regra de negócio não atendida | `SALDO_INSUFICIENTE`, `ABAIXO_DO_MINIMO`, `LIMITE_EXCEDIDO`, `RESIDUAL_ABAIXO_DO_MINIMO` |
| 429 | Limite de requisições excedido; a resposta traz `Retry-After` | `MUITAS_REQUISICOES` |
| 503 | Falha temporária, com retry seguro | `SERVICO_INDISPONIVEL` |

Código proposto do Plano B (seção 9.4): `MOVIMENTO_NAO_CONFIRMADO` — a solicitação segue em `FALHOU` quando falta movimento correspondente depois da janela de liquidação. Aparece em `mensagens[]` da consulta da solicitação, sem estado novo e sem sucesso presumido.

Regra: `ERRO_GENERICO` só como último recurso, sempre com correlação, `podeTentarNovamente` explícito e alerta operacional. Erro conhecido nunca vira genérico.

### Valores de `proximoPasso` nos exemplos

Valores usados nos exemplos do OpenAPI. São exemplos propostos; o campo é texto livre no OpenAPI, e a lista fechada fica para o dono do contrato (arquitetura e produto).

| Valor | Significado curto |
|---|---|
| `AGUARDAR_DATA_LIBERACAO` | Carência em curso: esperar a `dataLiberacao` informada |
| `SOLICITAR_RESGATE_CONFORME_CARENCIA` | Pedir o resgate só depois da carência ou no valor elegível |
| `CONSULTAR_ESTADO_E_SEGUIR_PROXIMO_PASSO` | Ler o estado atual da solicitação e agir conforme ele (corrida entre cancelar e liquidar, janela, estado) |
| `CORRIGIR_CAMPOS_E_TENTAR_NOVAMENTE` | Corrigir o campo inválido ou ausente e reenviar |
| `VOLTAR_AO_CATALOGO_ATUALIZADO` | Título inexistente ou indisponível: recarregar o catálogo |
| `AUTENTICAR_NOVAMENTE` | Token ausente, inválido ou expirado |
| `VERIFICAR_CONTA_E_PERMISSOES` | Contexto divergente ou escopo insuficiente |
| `VERIFICAR_IDENTIFICADOR_OU_CONTATAR_SUPORTE` | Recurso não encontrado ou não revelável |
| `AJUSTAR_SOLICITACAO_CONFORME_MENSAGEM` | Regra de negócio não atendida: ajustar valor ou pedido conforme a mensagem |
| `AGUARDAR_E_TENTAR_NOVAMENTE` | Limite de requisições (`429`): respeitar o `Retry-After` |
| `TENTAR_NOVAMENTE_MAIS_TARDE` | Falha temporária (`503`): repetir depois, com a mesma chave de idempotência |

---

## 7. Liquidação até as 17h × cancelamento até as 17:59 (premissa a validar)

O case informa liquidação até as 17h e janela de cancelamento das 00:00 às 17:59, sem reconciliar os dois horários. A semântica abaixo é **premissa/inferência declarada**, a validar com o dono da liquidação:

- **17h é a janela de processamento prevista**, não um corte instantâneo nem garantia de liquidação concluída às 17:00:00. `previsaoLiquidacao` informa esse horário previsto.
- **Cancelamento é aceito até as 17:59** do dia da solicitação **somente se a solicitação ainda não tiver sido liquidada**. Vale, como premissa, para solicitação de aplicação e de resgate pendentes.
- **A corrida é determinística:** liquidação e cancelamento disputam uma transição de estado atômica no servidor; quem gravar primeiro vence. Não existe estado intermediário visível nem dupla efetivação.
- Toda resposta de solicitação informa `estado`, `podeCancelar` e `prazoCancelamento`, para o canal nunca precisar inferir.

Resposta ao cenário “apliquei 16h50, cancelei 17h30 — onde está meu dinheiro?”:

| Situação às 17h30 | Resposta do cancelamento | Onde está o valor |
|---|---|---|
| Ainda pendente (janela atrasou ou não processou) | `200`, estado final `CANCELADA`, `podeCancelar: false` | Não foi aplicado; o valor retorna à conta conforme a regra declarada de estorno da solicitação cancelada, e a linha do tempo registra o cancelamento |
| Já liquidada (ex.: às 16h58) | `409 SOLICITACAO_JA_LIQUIDADA`, com estado final `LIQUIDADA_PENDENTE_POSICAO` (ou `ATIVA`, se já posicionada) em `resultado` e `proximoPasso: SOLICITAR_RESGATE_CONFORME_CARENCIA` | Está aplicado na operação criada; sair é por resgate, respeitada a carência do título |

Exemplo do segundo desfecho:

```json
{
  "mensagens": [
    {
      "codigo": "SOLICITACAO_JA_LIQUIDADA",
      "mensagem": "A solicitação já foi liquidada e não pode mais ser cancelada.",
      "proximoPasso": "SOLICITAR_RESGATE_CONFORME_CARENCIA",
      "podeTentarNovamente": false,
      "estadoFinal": "LIQUIDADA_PENDENTE_POSICAO",
      "podeCancelar": false,
      "prazoCancelamento": "2026-12-14T17:59:00-03:00",
      "idCorrelacao": "corr_exemplo_001"
    }
  ],
  "resultado": {
    "idSolicitacao": "sol_01JABC", "idOperacao": "op_03LMNO", "tipo": "APLICACAO",
    "estado": "LIQUIDADA_PENDENTE_POSICAO", "valor": 1000.00, "moeda": "BRL",
    "dataHoraSolicitacao": "2026-12-14T16:50:00-03:00", "dataHoraAtualizacao": "2026-12-14T16:58:00-03:00",
    "previsaoLiquidacao": "2026-12-14T17:00:00-03:00",
    "prazoCancelamento": "2026-12-14T17:59:00-03:00", "podeCancelar": false,
    "idCorrelacao": "corr_exemplo_001"
  }
}
```

---

## 8. Regras de integração

### Idempotência

- `POST` financeiro exige `Idempotency-Key`, **estável por intenção**: o canal gera uma chave quando o cooperado confirma uma intenção e reutiliza a mesma chave em retry, timeout ou reenvio da mesma intenção. Nova intenção, nova chave. Nunca gerar uma chave nova a cada tentativa — isso anula a proteção.
- Mesma chave + mesmo payload retorna a mesma solicitação, sem duplicar movimentação.
- Mesma chave + payload diferente retorna `409 CHAVE_IDEMPOTENCIA_REUTILIZADA`.
- Em `503`/timeout, o retry usa a mesma chave; o canal confirma o desfecho em `GET /api/v2/solicitacoes/{idSolicitacao}` quando tiver o identificador.

### Concorrência e estados

- Transição de estado atômica ou protegida por versão, inclusive na corrida liquidação × cancelamento (seção 7).
- Estados de solicitação (`estado`/`estadoAtual`): `SOLICITADA`, `EM_VALIDACAO`, `ACEITA_PENDENTE_LIQUIDACAO`, `LIQUIDADA`, `LIQUIDADA_PENDENTE_POSICAO`, `ATIVA`, `ENCERRADA`, `CANCELADA`, `REJEITADA`, `FALHOU`. Aplicação liquidada vai de `LIQUIDADA_PENDENTE_POSICAO` a `ATIVA`; resgate liquidado termina em `LIQUIDADA`. Elegibilidade é campo próprio, não estado. A posição exibida tem eixo próprio, `estadoPosicao` (`SEM_POSICAO_FINAL`, `ACEITA_PENDENTE_LIQUIDACAO`, `LIQUIDADA_PENDENTE_POSICAO`, `EM_CONCILIACAO`, `ATUALIZADA`, `DESATUALIZADA`, `DIVERGENTE`, `INDISPONIVEL`), distinto de `situacaoDataFreshness`, que mede só a idade do dado. Retry (`FALHOU → EM_VALIDACAO`) só antes da liquidação e com `podeTentarNovamente: true`; pós-liquidação aguarda conciliação.
- Resgate parcial não pode exceder o saldo elegível na aceitação nem deixar residual abaixo do mínimo sem regra explícita (`422 RESIDUAL_ABAIXO_DO_MINIMO`); resgate parcial liquidado não encerra a operação, que segue `ATIVA` com o residual.

### Cache e data freshness

- Consulta pode usar cache com `ETag`, TTL curto e invalidação por evento — subordinado à data freshness, nunca acima dela.
- Cache condicional: nas consultas de posição, detalhe e movimentações, a resposta `200` traz `ETag` (derivado da `dataBase` e do conteúdo; o algoritmo não é especificado). Quando o canal envia `If-None-Match` com o `ETag` atual, a API responde `304 Not Modified`, sem corpo, e o canal reaproveita a representação guardada, com a mesma `dataBase`. Estado de solicitação não usa cache condicional.
- Toda posição, catálogo e operação retorna `dataBase`, `idadeDadoSegundos` (idade/defasagem do dado, data age/lag) e, onde aplicável, `situacaoDataFreshness` (`ATUALIZADO`, `DEFASADO` ou `DESCONHECIDO`), para o canal rotular número defasado em vez de exibi-lo como atual.
- Estado de solicitação não fica preso em cache defasado: após aceite, a solicitação pendente aparece mesmo se a posição final ainda não atualizou.
- A métrica operacional é a idade/defasagem do dado servido, por endpoint e cooperativa, com alerta quando passar do limite acordado.

### Paginação e filtros

- Histórico usa cursor, limite máximo de 100 e ordenação estável.
- Filtros: produto, tipo, operação, estado e período (`dataInicio`/`dataFim`, período máximo de 24 meses — `P05`), conforme o OpenAPI. A resposta ecoa `filtrosAplicados` e traz `dataBase`, `idadeDadoSegundos` e `situacaoDataFreshness`.
- Não retornar histórico inteiro sem limite.

### Observabilidade

Logs, métricas e traces por endpoint, cooperativa, título e canal; latência, erro e saturação; código semântico de erro; tempo entre estados; idade/defasagem do dado servido; divergência de conciliação; chave de idempotência reutilizada; correlação ponta a ponta. Não logar token, dado sensível desnecessário ou payload financeiro completo sem necessidade.

---

## 9. Origem dos dados e faseamento

O contrato mistura quatro origens de dado. Separá-las é o que torna a proposta executável: nem tudo é “criar rota sobre tabela pronta”, e nem tudo exige tabela nova. A matriz abaixo classifica cada campo do OpenAPI pela **origem predominante**; quando um campo muda de origem conforme o contexto, a observação registra a origem secundária.

| Origem | Significado | Implicação de esforço |
|---|---|---|
| **EXISTE** | Coluna em `POSICAO`/`MOVIMENTO` ou campo já presente nas APIs do case | Exposição, mapeamento e teste de contrato; o risco é semântica e qualidade, não criação do dado |
| **DERIVADO** | Regra ou cálculo sobre dado existente, relógio ou estado | Motor de regra/cálculo com dono, exemplos conferíveis e teste de borda |
| **FONTE EXTERNA** | Catálogo de produto, conta corrente, calendário ou compliance | Integração e governança de fonte; sem fonte com dono, o campo não entra |
| **PERSISTÊNCIA NOVA** | Registro que hoje não existe nas tabelas entregues | Criar e operar registro/evento, com retenção, concorrência e conciliação |

`POSICAO` é a foto pós-liquidação em uma data-base e `MOVIMENTO` é o filme do que já foi realizado. Nenhuma das duas registra uma solicitação **aceita e aguardando liquidação**, suas transições, a chave de idempotência ou a divergência de conciliação. É por isso que estado acompanhável é construção nova, enquanto posição completa e histórico são, em essência, exposição do que já existe.

### 9.1 Matriz de campos

| Campo(s) do contrato | Origem | Fonte ou regra | Dono | Esforço / observação |
|---|---|---|---|---|
| `idCliente`, `numCooperativa`, `numConta`, `idOperacao` | EXISTE | `ID_CLIENTE`, `NUM_COOPERATIVA`, `NUM_CONTA`, `ID_OPERACAO` em `POSICAO`/`MOVIMENTO`; mesmos identificadores nas APIs do case | Core / dados | Mapeamento e autorização por contexto; IDs do contrato são opacos, sem expor chave interna desnecessária |
| `idTitulo`, `nome`, `tipo`, `valorMinimo`, `indexador`, `percentualIndexador`, `taxaBrutaAnual` | EXISTE | API de títulos disponíveis do case (`idPapel`, `nome`, `valorMinimo`, `taxaBrutaAnual`, `indexador`, `percentualIndexador`) e `PRODUTO`/`INDEXADOR`/`PERCENTUAL_INDEXADOR`/`TAXA_ANUAL` em `POSICAO` | Catálogo de produto | A fonte autoritativa continua sendo o catálogo (ver FONTE EXTERNA); o case prova que o dado já circula, não que `POSICAO` o contenha para título ainda não aplicado |
| `valorAplicado`, `valorBrutoAtual`, `jurosAcumulados`, `dataAplicacao`, `dataVencimento`, `dataFimCarencia`, `dataBase` | EXISTE | `VALOR_BRUTO_EMISSAO`, `VALOR_BRUTO_ATUAL`, `VALOR_JUROS`, `DATA_HORA_APLICACAO`, `DATA_VENCIMENTO`, `DATA_FIM_CARENCIA`, `DATA_POSICAO` em `POSICAO` | Dados + cálculo | `dataBase` herda a granularidade da carga: se `DATA_POSICAO` é só data, o horário vem do metadado da carga, não é inventado |
| `irEstimado`, `iofEstimado`, `valorLiquidoEstimado` | EXISTE | `VALOR_IR`, `VALOR_IOF`, `VALOR_LIQUIDO` em `POSICAO` | Cálculo + tributário | Chamam-se estimados porque valem na data-base; resgate em outra data ou parcial exige recálculo (DERIVADO) |
| `valorBruto`, `ir`, `iof`, `valorLiquido`, `dataLiquidacao` | EXISTE | `VALOR_BRUTO_MOVIMENTO`, `VALOR_IR_MOVIMENTO`, `VALOR_IOF_MOVIMENTO`, `VALOR_LIQUIDO_MOVIMENTO`, `DATA_HORA_MOVIMENTO` em `MOVIMENTO` | Core / dados | Vale para movimentação realizada; `dataLiquidacao` não prova quando a solicitação foi feita |
| `moeda`, `resumo`, `operacoes`, `titulos`, `itens`, `avisos`, `mensagens`, `resultado`, `proximoCursor`, `filtrosAplicados`, `valorFaltante` | DERIVADO | Convenção do contrato (`BRL`), agregação das operações listadas, envelope e paginação por cursor sobre ordenação estável | Arquitetura da API | Sem tabela nova; cursor exige chave de ordenação estável na consulta |
| `rentabilidadeBrutaPeriodo` | DERIVADO | `VALOR_BRUTO_ATUAL` e `VALOR_BRUTO_EMISSAO` de `POSICAO`, com regra para aportes e resgates parciais | Cálculo | Sem regra de período e de fluxo, o percentual induz comparação errada; dono do cálculo fecha a fórmula |
| `idadeDadoSegundos`, `situacaoDataFreshness`, `estadoPosicao` | DERIVADO | Relógio da consulta menos `DATA_POSICAO`/metadado da carga; situação por limite acordado de idade do dado | Dados + operação | Data freshness se mede, não se declara; limite e alerta são parâmetro operacional |
| `elegivel`, `elegivelResgate`, `motivoNaoElegivel`, `dataLiberacao`, `dataLiberacaoResgate` | DERIVADO | `DATA_FIM_CARENCIA`, vencimento, janela, saldo e regras do título/cooperativa aplicados ao contexto | Produto + cálculo + core | A regra é o produto; a data de liberação sai de `DATA_FIM_CARENCIA` quando o motivo é carência |
| `dataVencimentoEstimada`, `dataFimCarenciaEstimada` | DERIVADO | Data-base da consulta mais `prazoMeses`/`carenciaMeses` do catálogo | Catálogo + cálculo | Estimativa de prateleira; as datas definitivas nascem na aplicação e vão para `POSICAO` |
| `previsaoLiquidacao`, `prazoCancelamento`, `podeCancelar` | DERIVADO | Janela de liquidação, calendário, relógio e estado atual da solicitação (seção 7) | Liquidação + core | A regra é derivada, mas depende do estado persistido; sem estado confiável, `podeCancelar` vira chute |
| `codigo`, `mensagem`, `proximoPasso`, `podeTentarNovamente` | DERIVADO | Taxonomia de erros e mensagens aprovadas, mapeadas do motivo real retornado pelo core | Produto + suporte + compliance | O esforço é inventariar motivos do core; motivo desconhecido não vira texto inventado |
| `valor`, `dataBaseCalculo` | DERIVADO | `valor` é entrada do cooperado e, depois do aceite, atributo da solicitação persistida; `dataBaseCalculo` é o instante e a base do cálculo da prévia | Canal + cálculo | Na prévia, nada é persistido como movimentação; no aceite, `valor` passa a viver no registro da solicitação |
| `emissor`, `prazoMeses`, `carenciaMeses`, `liquidezAposCarencia`, `tributacao`, `custos`, `riscoResumo`, `janelaLiquidacao` | FONTE EXTERNA | Cadastro/catálogo de títulos e regras por cooperativa; não estão em `POSICAO`/`MOVIMENTO` para título ainda não aplicado | Produto + cooperativas + compliance | Exige fonte com dono, vigência e parametrização por singular; sem isso, comparação (US6) não é promovida |
| `garantia` (`tipo`, `limite`, `observacao`) | FONTE EXTERNA | Regulamento do FGCoop e elegibilidade do instrumento, com texto aprovado | Compliance | Premissa declarada na seção 11; nenhum valor é deduzido das tabelas do case |
| `regraTributariaId` | FONTE EXTERNA | Cadastro de regras tributárias versionadas por data de emissão/integralização (parâmetro `P17`); no catálogo (`TituloDisponivel`) a regra é consultada; o lote a herda do título na aplicação e a persiste (ver linha seguinte) | Tributário + cálculo + compliance | Mudança de lei com estoque preservado (como a Lei nº 15.588/2026, sancionada em 15/12/2026 e aguardando regulamentação) faz lotes do mesmo produto conviverem com regras diferentes; sem o identificador, o líquido de um lote antigo seria recalculado com regra nova. Valores nos exemplos são ilustrativos |
| `versaoRegra` | FONTE EXTERNA | Cadastro de regras do produto, com a versão vigente de cada regra; o catálogo e as prévias de aplicação e resgate usam a mesma versão (CA-US6-06). Valores de exemplo, ilustrativos | Produto + compliance | O formato da versão é definido pelo dono do cadastro; sem ele, o campo vem nulo |
| Saldo e limites da conta (insumo da pré-validação, sem campo próprio de resposta) | FONTE EXTERNA | Conta corrente e limites do cooperado/cooperativa | Core de conta corrente | Pré-validação sem saldo/limite reais só valida regra do título; a confirmação revalida |
| Calendário de dias úteis/feriados (insumo de previsão e janela) | FONTE EXTERNA | Calendário operacional da liquidação | Liquidação + operação | Sem calendário, previsão de liquidação em fim de semana/feriado é promessa sem base |
| `regraTributariaId` em `Operacao` (por lote) | PERSISTÊNCIA NOVA | Snapshot da regra tributária gravado no lote na aplicação/liquidação, a partir da data de emissão/integralização; `POSICAO` não tem coluna para isso | Dados + cálculo + tributário | Sem a regra persistida no lote, o líquido de um lote antigo seria recalculado com o cadastro atual e a posição mudaria de valor na virada de regra. O lote nunca re-resolve a regra depois de criado; `CA-US1-09` depende deste campo. Nas prévias, o mesmo campo é só leitura do cadastro de regras (FONTE EXTERNA, linha acima): prévia não persiste nada |
| `idSolicitacao`, `estado`, `estadoAtual`, `estadoFinal`, `dataHoraSolicitacao`, `dataHoraAtualizacao`, `dataSolicitacao`, `solicitacoesPendentes` | PERSISTÊNCIA NOVA | Registro de solicitação com máquina de estados, criado no aceite e atualizado por evento do core/liquidação ou por conciliação | Core + liquidação (ou borda, no fallback da seção 9.4) | É a frente nova mais pesada: sem ela, aplicação aceita continua invisível até a carga |
| `eventos`, `dataHora`, `descricao` | PERSISTÊNCIA NOVA | Linha do tempo append-only de transições da solicitação/operação, com previsão vigente em cada evento | Core + liquidação | `descricao` de evento não é `DESCRICAO_MOVIMENTO`: aquela descreve o realizado, esta descreve a transição |
| `idMovimentacao` e o vínculo `idSolicitacao` dentro de `Movimentacao` | PERSISTÊNCIA NOVA | `MOVIMENTO` não traz chave própria da linha nem referência à solicitação; identidade estável e vínculo precisam ser gerados e gravados | Dados + core | Sem isso, histórico consolidado não liga solicitação, movimento e posição sem ambiguidade |
| `idCorrelacao` e o registro de `Idempotency-Key` com seu desfecho | PERSISTÊNCIA NOVA | Correlação ponta a ponta e registro chave → solicitação/desfecho, com retenção acordada | Arquitetura + segurança | Header sozinho não é idempotência; sem registro, retry pode duplicar movimentação |
| Conciliação, divergência e cache/read model (insumos de US7, sem campo próprio além de data freshness) | PERSISTÊNCIA NOVA | Registro de conferência posição × movimento × solicitação, fila de divergência e, se adotado, projeção de leitura com invalidação por evento | Dados + operação | Cache é opcional e condicionado; conciliação não é: é ela que impede número divergente de ser exibido como certo |

Fora dos campos de corpo, os headers seguem a mesma leitura: `Authorization`/`client_id` são FONTE EXTERNA (identidade, seção 3); `X-Correlation-Id` e `Idempotency-Key` só funcionam com o registro de PERSISTÊNCIA NOVA acima; filtros `produto`, `tipo`, `idOperacao`, `estado`, `dataInicio`, `dataFim`, `cursor` e `limite` do histórico são DERIVADO (consulta sobre `MOVIMENTO` e sobre o vínculo com a solicitação).

### 9.2 Leitura por rota

| Rota | Origem predominante | O que é novo nela |
|---|---|---|
| `POST /api/v2/titulos/disponiveis` | FONTE EXTERNA | Catálogo completo com regra e elegibilidade por contexto; a API do case só expõe mínimo, taxa e indexador |
| `GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/posicao` | EXISTE | Consolidado derivado e `solicitacoesPendentes`, que dependem do registro de solicitação |
| `GET /api/v2/operacoes/{idOperacao}/detalhes` | EXISTE | Elegibilidade e data freshness derivadas; nenhum dado financeiro novo |
| `GET /api/v2/solicitacoes/{idSolicitacao}/linha-do-tempo` | PERSISTÊNCIA NOVA | Eventos de transição da solicitação; não há como reconstruí-los de `POSICAO`/`MOVIMENTO` |
| `GET /api/v2/cooperativas/{numCooperativa}/contas/{numConta}/movimentacoes` | EXISTE | Consolidação por conta, `idMovimentacao` estável e vínculo com a solicitação |
| `POST /api/v2/titulos/aplicar/pre-validacao` | FONTE EXTERNA | Saldo/limites, regra do título e calendário; a prévia em si não persiste movimentação |
| `POST /api/v2/titulos/aplicar` | PERSISTÊNCIA NOVA | Criação da solicitação, estado, idempotência e previsão acompanhável |
| `POST /api/v2/titulos/resgatar/pre-validacao` | DERIVADO | Recálculo de líquido/impostos sobre `POSICAO` para o valor e a data pedidos |
| `POST /api/v2/titulos/resgatar` | PERSISTÊNCIA NOVA | Solicitação de resgate com estado, idempotência e corrida com cancelamento |
| `POST /api/v2/solicitacoes/{idSolicitacao}/cancelamento` | PERSISTÊNCIA NOVA | Transição atômica sobre o estado persistido; a janela 17:59 já existe no case, o estado confiável não |
| `GET /api/v2/solicitacoes/{idSolicitacao}` | PERSISTÊNCIA NOVA | Leitura do registro de solicitação; rota nova porque o recurso é novo |

### 9.3 Leitura por história

| US | Quanto é exposição | Quanto é construção nova |
|---|---|---|
| US1 · Posição completa | Predominante: bruto, líquido, impostos, datas e data-base já estão em `POSICAO` | Consolidado, elegibilidade derivada e pendente separado, que depende de US2 |
| US2 · Estado e linha do tempo | Mínima: só o desfecho realizado aparece em `MOVIMENTO`/`POSICAO` | Predominante: solicitação, estados, eventos, idempotência e concorrência |
| US3 · Histórico consolidado | Predominante: movimentações realizadas estão em `MOVIMENTO` | Identidade estável da linha, vínculo com a solicitação e conciliação com a posição |
| US4 · Prévia antes de confirmar | Parcial: posição e regra de carência existentes | Saldo/limites externos, recálculo e revalidação na confirmação |
| US5 · Bloqueio e falha explicados | Parcial: motivos de regra deriváveis de carência/janela | Inventário de motivos do core, taxonomia e correlação auditável |
| US6 · Comparar RDC, LCI e LCA | Mínima: mínimo, taxa e indexador da API do case | Catálogo governado com carência, liquidez, tributação, custo, risco e garantia |
| US7 · Data freshness e conciliação | Parcial: idade do dado derivável da data-base | Conciliação, divergência, alertas, cache condicionado e rastreabilidade |

### 9.4 Faseamento e Plano B

O faseamento segue as ondas do trade-off; não é um cronograma paralelo.

1. **Exposição do existente primeiro (início da Onda 1, sobre a Onda 0 de regras e taxonomia).** Posição completa e detalhe a partir de `POSICAO`, histórico a partir de `MOVIMENTO`, elegibilidade e idade do dado derivadas, erro semântico na borda. Limite honesto desta fase: a data-base pode continuar D1 e não há estado pré-liquidação — o canal mostra a data-base e não finge tempo real.
2. **Frente nova pesada (Onda 1, em paralelo à exposição).** Registro de solicitação/estado/eventos, idempotência e conciliação mínima, com dependência nomeada do core/liquidação para eventos de aceite, liquidação, rejeição e falha. É o que sustenta US2 e a parte nova de US1/US3/US7; por isso US2, US7 e D0 seguem tamanho relativo **G** — a matriz confirma o peso, não o reduz.
3. **Regra e decisão sobre a base (Ondas 2–3).** Pré-validação completa com saldo/limites, histórico conciliado, cache condicionado e comparação com catálogo governado. Catálogo sem fonte com dono não bloqueia o núcleo, mas bloqueia promover US6 além do essencial.

**Plano B se o core não expuser eventos no trimestre.** Gatilho: na DoR da Onda 1, core/liquidação não confirmam eventos de aceite/liquidação/rejeição com dono e prazo — decisão de produto + arquitetura + core, registrada antes de codificar US2. Nesse cenário, a solicitação é registrada **na borda** (API de investimentos) no aceite, com estado mínimo e honesto: `ACEITA_PENDENTE_LIQUIDACAO` com previsão, e desfecho fechado por conciliação com `MOVIMENTO`/`POSICAO` (movimento/posição correspondentes ⇒ a conciliação fecha o desfecho como liquidado, com o estado final conforme a máquina da aplicação: `LIQUIDADA_PENDENTE_POSICAO` e depois `ATIVA`; ausência após a janela ⇒ a solicitação segue em `FALHOU`, sem estado novo, com o código `MOVIMENTO_NAO_CONFIRMADO` (proposto) em `mensagens[]` e alerta operacional, nunca sucesso presumido). `FALHOU` com `MOVIMENTO_NAO_CONFIRMADO` não é retentável: aguarda conciliação (`podeTentarNovamente: false`), para não duplicar uma aplicação que pode ter liquidado. O dono do contrato deve confirmar esse comportamento. A linha do tempo mostra só eventos que a borda conhece — solicitação, aceite, cancelamento solicitado/confirmado e desfecho conciliado; estados intermediários finos (`EM_VALIDACAO`, `LIQUIDADA_PENDENTE_POSICAO`) e a linha do tempo completa ficam para o segundo momento, quando houver eventos do core. `podeCancelar` passa a significar “dentro da janela e sem evidência de liquidação”, e o cancelamento é confirmado de forma assíncrona pelo desfecho — o canal não promete cancelamento garantido até as 17:59. O que o cooperado ganha mesmo no fallback: a aplicação deixa de ser invisível, com previsão e desfecho explicável; o que ele não ganha: estado fino em tempo real.

---

## 10. Impactos positivos da solução

| Impacto | Como aparece |
|---|---|
| Menos invisibilidade | Operação aceita aparece como pendente antes da posição final |
| Menos bloqueio percebido | Carência, janela e erro têm motivo, data de liberação e próximo passo |
| Mais confiança | Bruto, líquido estimado, impostos, datas completas e data-base no mesmo contrato |
| Data freshness visível | Canal sabe há quanto tempo o dado foi atualizado e rotula defasagem |
| Menos suporte | Cooperado e cooperativa veem a mesma linha do tempo e o mesmo estado final |
| Melhor decisão | Título mostra carência, liquidez, custo, risco, garantia e elegibilidade antes da aplicação |
| Base para evolução | Simulador, alertas e comparação passam a usar dado confiável |
| Melhor operação | Erro semântico e correlação reduzem investigação manual |
| Melhor performance com controle | Cache subordinado à data freshness, à invalidação e à observabilidade |

---

## 11. Impactos regulatórios e de conduta

Esta seção é leitura de produto/risco, não parecer jurídico. Compliance deve validar textos, regras e obrigações aplicáveis ao sistema cooperativo fictício e às singulares.

### 11.1 Impactos positivos

| Tema | Efeito esperado |
|---|---|
| Transparência | Custo, imposto, carência, liquidez, garantia e líquido estimado ficam visíveis antes e depois da contratação |
| Reclamação | Menos invisibilidade tende a reduzir reclamação e retrabalho; quando houver demanda, a linha do tempo ajuda a resposta conclusiva |
| Conduta | Separar informação/comparação de recomendação personalizada reduz risco de venda inadequada |
| Suitability | Campos de risco, garantia, carência e custo apoiam a verificação de adequação quando houver recomendação |
| Auditoria | Estado, correlação, eventos e conciliação criam trilha reconstruível |
| Garantia | Comunicação correta do FGCoop evita prometer cobertura além do regulamento |
| Operação | Erro semântico e observabilidade melhoram detecção de falha e resposta a incidente |

Referências de contexto:

- reclamação registrada no Banco Central exige resposta conclusiva da instituição em até 10 dias úteis, conforme a Resolução BCB nº 222/2022;
- recomendação direcionada a cliente específico exige verificação de adequação ao perfil, conforme a Resolução CVM nº 30/2021, quando aplicável ao ator e à operação;
- **FGCoop como premissa declarada:** assume-se, a validar contra o regulamento vigente, proteção de créditos elegíveis em cooperativas associadas até R$ 250 mil por CPF/CNPJ por instituição. O campo `garantia.limite` carrega essa premissa com ressalva explícita; nenhum texto de canal pode prometer cobertura integral ou para instrumento não elegível.

### 11.2 Impactos negativos ou riscos criados

| Risco | Como pode acontecer | Mitigação |
|---|---|---|
| Líquido lido como garantido | Estimativa exibida sem premissa/data-base | Rotular estimativa, mostrar impostos/custos e data-base do cálculo |
| Estado pendente lido como liquidado | Linguagem ambígua no canal | Estados nomeados, previsão separada de conclusão e teste de compreensão |
| Cancelamento lido como garantido até 17:59 | Cooperado ignora que liquidação anterior vence | `podeCancelar`/`prazoCancelamento` na resposta e estado final explícito no conflito |
| Recomendação disfarçada | Ordenação/comparação induz escolha sem suitability | Separar educação, comparação e recomendação; governança de conduta |
| Garantia superprometida | Texto sugere cobertura total ou para qualquer título | Mostrar tipo, limite da premissa, elegibilidade e observação do regulamento |
| Dado pessoal exposto | API retorna operação de outro cooperado ou log excessivo | Conferência de contexto com `403` anti-enumeração, minimização, auditoria e testes de acesso |
| Imposto/cálculo errado | IR, IOF, rentabilidade ou indexador com método incorreto | Dono do cálculo, exemplos conferíveis, testes e conciliação |
| Cache defasado | Posição rápida, mas velha | Data-base, idade/defasagem do dado, TTL, invalidação e métrica de data freshness |
| Regra divergente por cooperativa | Singulares com título/limite diferentes | Parametrização e piloto com perfis distintos |
| Retenção indevida de evidência | Guardar dado além do necessário ou apagar trilha cedo demais | Política de retenção validada por compliance/privacidade |

### 11.3 O que a solução não resolve sozinha

- Não substitui suitability quando houver recomendação personalizada.
- Não altera carência, liquidez ou regra de liquidação; apenas as torna visíveis e determinísticas no contrato.
- Não garante captação, NPS ou uso digital sem adoção dos canais e operação consistente.
- Não elimina ponto de auditoria de renda variável.
- Não autoriza prometer garantia, rentabilidade ou liquidez além da regra do título.

---

## 12. Handoff para desenvolvimento

Checklist mínimo antes de codificar:

- [ ] Confirmar donos de core, liquidação, cálculo, canais, suporte e compliance.
- [ ] Validar as premissas declaradas: modelo de identidade/escopos/mTLS, semântica 17h × 17:59 e limite do FGCoop.
- [ ] Fechar estados e transições permitidas/proibidas, incluindo resgate parcial e vencimento.
- [ ] Fechar taxonomia de erros e mensagens, sem código numérico duplicado.
- [ ] Definir fonte da verdade de posição, movimentação, estado e cálculo, e o catálogo de títulos com dono, conforme a matriz de origem da seção 9 — incluindo o gatilho do fallback de estado na borda.
- [ ] Definir idempotência, concorrência e retry conforme as seções 7 e 8.
- [ ] Definir autorização por cooperado, conta, cooperativa e operação, com testes anti-enumeração.
- [ ] Definir cache, TTL, invalidação e idade/defasagem máxima aceitável do dado por endpoint.
- [ ] Definir paginação, filtros e limites.
- [ ] Definir observabilidade, alertas e runbook.
- [ ] Criar testes de contrato, estado, cálculo, conciliação, carga e acesso indevido.
- [ ] Validar textos de risco, garantia, custo e líquido estimado com compliance.
- [ ] Pilotar com monitoramento de guardrails e possibilidade de reversão.

---

## 13. Collection de exemplo

A collection `collection-api-renda-fixa.json` acompanha este documento em formato Postman Collection v2.1, com as 11 operações do contrato, corpos idênticos aos do OpenAPI e, em cada item, uma resposta de sucesso e uma de erro salvas no envelope único — incluindo o `409 PRODUTO_EM_CARENCIA` e os dois desfechos do cancelamento.

Variáveis: `baseUrl` (sandbox fictício), `token` (de exemplo), `correlationId`, `idCliente`, `numCooperativa`, `numConta`, `idTitulo`, `idOperacao`, `idSolicitacao` e uma chave de idempotência fixa de exemplo por intenção (`chaveIdempotenciaAplicacao`, `chaveIdempotenciaResgate`, `chaveIdempotenciaCancelamento`). As chaves fixas ensinam o comportamento certo: retry da mesma intenção reutiliza a mesma chave; só uma nova intenção gera uma nova.

---

## 14. Comunicação, changelog, migração e rollout

Contrato entregue sem comunicação é integração quebrada esperando acontecer. O plano completo está em [`comunicacao-e-migracao-api.md`](comunicacao-e-migracao-api.md) e o registro de mudanças em [`changelog-api-renda-fixa.md`](changelog-api-renda-fixa.md); aqui ficam os compromissos que este documento assume:

- **Changelog como parte do contrato:** toda mudança visível para o consumidor entra no changelog no mesmo change que altera OpenAPI/Swagger/collection, classificada como Added/Changed/Deprecated/Removed e com compatibilidade declarada (aditiva, exige ação ou breaking). Breaking só em versão maior nova.
- **Homologação por onda, antes de produção:** cada onda abre homologação com contrato congelado, ambiente, massa de teste e checklist de aceite do consumidor — incluindo contract tests e os cenários de borda de carência, cancelamento 17h × 17:59, retry idempotente e dado defasado. Datas são marcos relativos por onda, com campos `[data]` a preencher; janelas em semanas são premissa a confirmar com os consumidores.
- **GMUD governa a mudança:** cada onda e a remoção da v1 passam por GMUD aprovada (risco, janela, evidência de homologação, rollback ensaiado, go/no-go e revisão pós-mudança), com trilha proporcional ao risco — mudança padrão pré-aprovada para o aditivo, emergencial registrada para o urgente. O comunicado técnico aos consumidores referencia o número da GMUD e as datas aprovadas nela.
- **Modelo de e-mail pronto:** anúncio, abertura de homologação, lembrete de prazo, go-live e depreciação seguem o modelo do guia de migração — contexto, o que muda, o que exige ação, prazos, consequência de não migrar e canal de dúvidas com office hours.
- **Migração v1 → v2 assistida:** de-para de rotas, campos, envelope, erros, idempotência e autenticação no guia; endpoints sem equivalente neste trimestre (posição de cliente e extratos) permanecem na v1, fora da depreciação.
- **Rollout gradual e reversível:** piloto por feature flag (cooperativa/canal), monitoramento de adoção e erro por consumidor, rollback ensaiado sem perder solicitação já aceita e expansão condicionada a guardrails e jornada, não a calendário.
- **Depreciação formal da v1:** janela de coexistência anunciada com data, uso residual medido por consumidor e remoção só com uso zerado ou exceção registrada.
