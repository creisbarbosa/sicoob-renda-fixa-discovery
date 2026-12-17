# Análise e classificação dos feedbacks

> **Antes de ler:** Este documento lê os 26 feedbacks de cooperados e mostra quais problemas aparecem mais. Serve para quem quer ver a evidência por trás da decisão. Cada feedback foi classificado por causa (o que gera a dor), e não apenas pelo que o cooperado disse. Termos técnicos estão explicados no [glossário](../entrega/glossario.md).

## Case de Analista de Produtos Sênior (Investimentos) — renda fixa em sistema cooperativo

**Sistema fictício analisado:** SISCOOP TOP BRASIL
**Produtos em foco:** RDC, LCI e LCA
**Data da análise:** 14/12/2026
**Corpus:** 26 feedbacks de cooperados e 11 sugestões de cooperativas
**Metodologia:** dimensões independentes, codebook prévio, teste "se corrigíssemos só isso, a dor sumiria?" para mecanismo primário, separação entre severidade, recorrência e confiança, e relação com objetivos por caminho causal

> Este documento aplica a metodologia previamente definida em [`metodologia-classificacao-feedbacks.md`](metodologia-classificacao-feedbacks.md). Ele classifica separadamente os 26 feedbacks de cooperados e as 11 sugestões de cooperativas — corpora distintos, sem soma entre eles —, sintetiza padrões por jornada, dor e mecanismo, compara cooperados e cooperativas e formula hipóteses de problema raiz. Ele ainda não escolhe a solução priorizada nem ordena o backlog; essas decisões exigem a etapa seguinte de restrições, alternativas e critérios de priorização.

---

## Sumário

1. [Leitura executiva](#1-leitura-executiva)
2. [Como ler esta análise](#2-como-ler-esta-análise)
3. [Classificação dos feedbacks dos cooperados](#3-classificação-dos-feedbacks-dos-cooperados)
4. [Classificação das sugestões das cooperativas](#4-classificação-das-sugestões-das-cooperativas)
5. [Síntese quantitativa descritiva](#5-síntese-quantitativa-descritiva)
6. [Síntese por jornada](#6-síntese-por-jornada)
7. [Síntese por mecanismo](#7-síntese-por-mecanismo)
8. [Comparação entre cooperados e cooperativas](#8-comparação-entre-cooperados-e-cooperativas)
9. [Relação com guardrails e metas](#9-relação-com-guardrails-e-metas)
10. [Hipóteses de problema raiz](#10-hipóteses-de-problema-raiz)
11. [Relação com o backlog trimestral](#11-relação-com-o-backlog-trimestral)
12. [Evidências faltantes](#12-evidências-faltantes)
13. [Conclusão da análise](#13-conclusão-da-análise)

---

## 1. Leitura executiva

A classificação completa mostra que a insatisfação com renda fixa não se resume a “o aplicativo é ruim”. Há um padrão mais específico e mais acionável:

> **O cooperado não consegue formar uma representação confiável do próprio investimento no canal digital: não entende bem o produto antes de aplicar, não enxerga a aplicação com data freshness (há quanto tempo o dado foi atualizado) e estado claros depois de aplicar, não sabe quanto tem líquido, quando vence, quando pode resgatar e por que uma movimentação falhou.**

Esse padrão aparece em três mecanismos primários que, somados, concentram **13 dos 26 feedbacks de cooperados**:

- `INFO_PRODUTO`: 5 itens;
- `EXPOSICAO_DADO`: 4 itens;
- `DATA_FRESHNESS_ESTADO`: 4 itens.

É um **grupo de causas reunido por interpretação nossa, formado por três mecanismos distintos**, não um mecanismo único: nenhum deles domina isolado (o maior tem 5 de 26, e `INDETERMINADO` empata com dois deles, com 4). A soma só faz sentido porque os três descrevem facetas da mesma representação do investimento — entender o produto, enxergar o dado e saber quão atual ele está e em que estado a operação se encontra. Recodificando os itens contestáveis do agrupamento (C09, C01 e C04), ele cai para **10 de 26** (ver sensibilidade nas seções 5.1 e 10.3); a conclusão qualitativa se sustenta pela corroboração técnica — APIs que expõem só o bruto, campos que existem em `POSICAO` e não chegam ao canal, carga D1 e `ERRO_GENERICO` —, não por uma maioria aritmética.

Outros mecanismos relevantes são:

- quatro itens com mecanismo ainda `INDETERMINADO`, três deles graves (severidade alta) e um de severidade indeterminada;
- `UX_ENCONTRABILIDADE`: 3 itens;
- `EXECUCAO_ERRO`: 2 itens;
- `DESENHO_ECONOMICO_PRATELEIRA`: 2 itens;
- `PERFORMANCE_DISPONIBILIDADE`: 1 item;
- `CONDUTA_CONFIANCA`: 1 item como mecanismo primário, embora confiança apareça como consequência em muitos outros.

A leitura por jornada reforça o mesmo ponto. Entre os cooperados, as etapas primárias mais recorrentes são:

- `ACOMPANHAR`: 9 de 26;
- `RESGATAR`: 5 de 26;
- `APLICAR`: 4 de 26;
- `ENTENDER`: 4 de 26.

Essas quatro etapas somam 22 de 26; os 4 restantes são `HISTORICO_CONFERENCIA` (1), `COMPARAR_DECIDIR` (1) e etapa `INDETERMINADA` (2), conforme a tabela da seção 5.2.

Ou seja, o problema não está só na compra do produto. Ele está fortemente no **pós-aplicação**: acompanhar, confiar, entender o resultado e conseguir sair quando a regra permite.

As sugestões das cooperativas triangulam parte desse diagnóstico:

- reclamação no BACEN por invisibilidade do investimento no dia da aplicação;
- aba de investimentos indisponível em horários de pico;
- pedidos de rentabilidade percentual, histórico de resgates e comparação com CDI.

Ao mesmo tempo, 3 das 11 sugestões das cooperativas são pedidos de prateleira — Tesouro Direto, LF e novos fundos. Eles podem ser oportunidades estratégicas, mas **não explicam nem corrigem diretamente** erro, atraso, invisibilidade e falta de informação na jornada atual de RDC, LCI e LCA.

A hipótese de problema raiz mais forte, ainda a ser confrontada com restrições e alternativas, é:

> **A plataforma de renda fixa não expõe, com data freshness, estado e linguagem suficientes, as informações necessárias para o cooperado entender, acompanhar e movimentar seu investimento com confiança. Parte dos dados já existe na base, mas não chega ao canal; outra parte depende de regra, conteúdo de produto e comunicação de estado que hoje são insuficientes ou genéricas.**

Essa hipótese não elimina outros problemas. Performance em pico, erros de aplicação/resgate, valor mínimo e encontrabilidade também importam. Mas ela organiza um conjunto recorrente de dores, conecta cooperados e cooperativas, relaciona-se com APIs e tabelas e afeta guardrails antes de afetar metas comerciais.

---

## 2. Como ler esta análise

### 2.1 Identificadores

- `C01` a `C26`: feedbacks dos cooperados;
- `S01` a `S11`: sugestões das cooperativas.

Os corpora são analisados separadamente e comparados depois. Contagens de cooperados usam denominador 26; contagens de cooperativas usam denominador 11.

### 2.2 Campos de cada item

Cada item registra:

- citação original;
- natureza da evidência;
- ator afetado;
- etapa primária da jornada;
- dor ou consequência;
- Job To Be Done inferido;
- mecanismo primário e secundário;
- hipóteses alternativas quando relevantes;
- corroboração nos materiais;
- severidade e confiança;
- impacto em guardrails e metas por caminho causal;
- evidência faltante.

### 2.3 Cuidados de interpretação

- Recorrência na amostra não é prevalência na base de cooperados;
- Severidade não é frequência;
- Confiança baixa no mecanismo não significa dor irrelevante;
- Pedido de funcionalidade ou prateleira não é, automaticamente, dor comprovada;
- Mecanismo primário é a melhor hipótese acionável com a evidência disponível, não uma causa técnica provada;
- Impacto em meta é registrado por caminho causal, sem contagem múltipla do mesmo problema.

---

## 3. Classificação dos feedbacks dos cooperados

### C01 — Simulação de resgate antecipado

> “Seria ótimo se o app tivesse uma opção de simulação para entender o impacto de resgatar os investimentos mais cedo.”

- **Natureza:** `PEDIDO_FUNCIONALIDADE`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `RESGATAR`, secundariamente `COMPARAR_DECIDIR`
- **Dor:** não sabe o impacto financeiro de resgatar antes do prazo
- **Job inferido:** decidir se vale sair agora, conhecendo valor líquido, impostos e consequências
- **Mecanismo primário:** `INFO_PRODUTO`
- **Mecanismo secundário:** `EXPOSICAO_DADO`
- **Corroboração:** `COMPATIVEL` — APIs não expõem líquido, IR, IOF, carência completa nem simulação; backlog já prevê API de simulador
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** guardrail de transparência favorecido se a simulação for correta; NPS e canal digital prejudicados diretamente pela ausência; captação afetada indiretamente pela qualidade da decisão
- **Evidência faltante:** regra de resgate antecipado, cálculo de líquido, carência, penalidades e premissas da simulação

### C02 — Falta de filtros

> “A falta de filtros dificulta acompanhar os investimentos.”

- **Natureza:** `PEDIDO_FUNCIONALIDADE`, secundariamente `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`
- **Dor:** dificuldade para organizar e encontrar investimentos
- **Job inferido:** acompanhar a carteira sem esforço manual excessivo
- **Mecanismo primário:** `UX_ENCONTRABILIDADE`
- **Mecanismo secundário:** `EXPOSICAO_DADO`
- **Corroboração:** `COMPATIVEL` — API de posição lista operações, sem filtros documentados
- **Severidade:** `BAIXA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital prejudicados diretamente em grau leve; captação apenas indiretamente
- **Evidência faltante:** quantidade típica de operações por cooperado e critérios de filtro desejados

### C03 — Erro ao resgatar

> “Tento resgatar e retorna erro toda vez”

- **Natureza:** `SINTOMA`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `RESGATAR`
- **Dor:** não consegue resgatar e não sabe o motivo
- **Job inferido:** retirar o dinheiro quando a regra permite, com previsibilidade
- **Mecanismo primário:** `EXECUCAO_ERRO`
- **Hipóteses alternativas:** `REGRA_ELEGIBILIDADE`, `INFO_PRODUTO`, `PERFORMANCE_DISPONIBILIDADE`, saldo ou janela operacional
- **Corroboração:** `COMPATIVEL` — API de resgate retorna apenas `ERRO_GENERICO`
- **Severidade:** `ALTA`
- **Confiança:** `BAIXA` quanto à causa exata; `MEDIA` quanto à falha de tratamento/comunicação do erro
- **Impacto:** guardrail de acesso ao dinheiro e confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** código real do erro, produto, carência, saldo, horário, tentativa e mensagem exibida

### C04 — Alertas de vencimento

> “Faltam alertas ou notificações para me avisar sobre o vencimento dos meus investimentos.”

- **Natureza:** `PEDIDO_FUNCIONALIDADE`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`
- **Dor:** pode perder o momento de decidir sobre vencimento, resgate ou reaplicação
- **Job inferido:** ser avisado a tempo para agir sobre o investimento
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` — tabela `POSICAO` tem data completa de vencimento; API de detalhes mostra apenas ano no exemplo
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital prejudicados diretamente; captação pode ser prejudicada indiretamente se o vencimento não virar reaplicação
- **Evidência faltante:** regra de alerta, canal, antecedência, consentimento e comportamento no vencimento

### C05 — Processo confuso, demorado e sem informações

> “O processo de investir é muito confuso e demorado. Faltam informações.”

- **Natureza:** `PERCEPCAO`, secundariamente `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada primária:** `APLICAR`; secundariamente `ENTENDER`
- **Decomposição:** `C05a` confuso; `C05b` demorado; `C05c` faltam informações
- **Dor:** não consegue investir com clareza e eficiência
- **Job inferido:** investir entendendo o que está contratando, sem esforço excessivo
- **Mecanismo primário:** `INFO_PRODUTO`
- **Mecanismos secundários:** `UX_ENCONTRABILIDADE`; `PERFORMANCE_DISPONIBILIDADE` como hipótese para demora
- **Corroboração:** `COMPATIVEL` — API de títulos disponíveis expõe poucos atributos e não mostra carência, liquidez, risco, garantia, custos ou líquido estimado
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA` quanto à falta de informação; `BAIXA` quanto à causa da demora
- **Impacto:** guardrail prejudicado indiretamente se houver contratação mal compreendida; NPS, captação e canal digital prejudicados diretamente por abandono ou esforço
- **Evidência faltante:** etapa da confusão, tempo de conclusão, abandono e informação ausente

### C06 — Dinheiro parado e impossibilidade de retirar

> “Meu dinheiro fica parado para sempre e não consigo retirar”

- **Natureza:** `SINTOMA`, secundariamente `PERCEPCAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `RESGATAR`
- **Dor:** não consegue acessar o dinheiro e não entende o motivo
- **Job inferido:** recuperar liquidez com previsibilidade
- **Mecanismo primário:** `INDETERMINADO`
- **Hipóteses alternativas:** `REGRA_ELEGIBILIDADE`, `EXECUCAO_ERRO`, `INFO_PRODUTO`, `UX_ENCONTRABILIDADE`, `DATA_FRESHNESS_ESTADO`
- **Corroboração:** `COMPATIVEL` — fim de carência existe na tabela e não é exposto; erro de resgate é genérico
- **Severidade:** `ALTA`
- **Confiança:** `BAIXA` quanto ao mecanismo
- **Impacto:** guardrail de acesso ao dinheiro e confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** produto, aplicação, carência, vencimento, tentativa e mensagem recebida

### C07 — Valores mínimos altos

> “Valores mínimos muito alto”

- **Natureza:** `OBSERVACAO`, secundariamente `PERCEPCAO`
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `APLICAR`
- **Dor:** barreira para começar ou continuar investindo com valores menores
- **Job inferido:** investir com o valor disponível
- **Mecanismo primário:** `DESENHO_ECONOMICO_PRATELEIRA`
- **Mecanismo secundário:** `REGRA_ELEGIBILIDADE`
- **Corroboração:** `COMPATIVEL` — exemplos da API mostram valor mínimo de R$ 1.000
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital prejudicados diretamente para quem é excluído; captação prejudicada diretamente ao impedir tickets menores
- **Evidência faltante:** distribuição de saldos/tickets, regra por produto e cooperativa, custo e efeito em funding

### C08 — Só opção de investir R$ 1.000

> “Só tem opção de investir 1000 reais”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `APLICAR`
- **Dor:** não consegue investir valor menor ou diferente do mínimo percebido
- **Job inferido:** começar a investir com o valor disponível
- **Mecanismo primário:** `DESENHO_ECONOMICO_PRATELEIRA`
- **Mecanismo secundário:** `REGRA_ELEGIBILIDADE`
- **Corroboração:** `CORROBORADO` quanto ao exemplo de `valorMinimo` de R$ 1.000 na API
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA` quanto ao mínimo exemplificado; `MEDIA` quanto ao alcance
- **Impacto:** captação e canal digital prejudicados diretamente; NPS prejudicado para cooperados excluídos
- **Evidência faltante:** regra real por produto/cooperativa e demanda por tickets menores

### C09 — “Cadê meu dinheiro”

> “Cade meu dinheiro”

- **Natureza:** `PERCEPCAO`, secundariamente `SINTOMA`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`
- **Dor:** não localiza ou não reconhece o próprio investimento
- **Job inferido:** confirmar onde o dinheiro está e quanto vale
- **Mecanismo primário:** `DATA_FRESHNESS_ESTADO`
- **Hipóteses alternativas:** `EXPOSICAO_DADO`, `UX_ENCONTRABILIDADE`, `EXECUCAO_ERRO`, histórico insuficiente
- **Corroboração:** `COMPATIVEL` — carga D1, liquidação até as 17h e relatos semelhantes de invisibilidade
- **Severidade:** `ALTA`
- **Confiança:** `BAIXA` quanto à causa exata; `MEDIA` quanto à família data freshness/estado
- **Nota de codificação (contestável):** C09 é mantido em `DATA_FRESHNESS_ESTADO` porque a pergunta é de localização/visibilidade do investimento, compatível com carga D1 e liquidação até as 17h; difere de C06, C13 e C15, que afirmam impossibilidade de retirar ou movimentar sem indicar invisibilidade, e por isso ficaram `INDETERMINADO`. Ainda assim, a recodificação de C09 para `INDETERMINADO` é defensável — ele entra no teste de sensibilidade das seções 5.1 e 10.3
- **Impacto:** guardrail de confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** operação realizada, horário, estado, tela consultada e previsão comunicada

### C10 — Botão de resgate não encontrado

> “Não encontro o botão de resgatar”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `RESGATAR`
- **Dor:** não consegue iniciar o resgate pela interface
- **Job inferido:** encontrar e executar o resgate sem ajuda
- **Mecanismo primário:** `UX_ENCONTRABILIDADE`
- **Mecanismo secundário:** `INFO_PRODUTO`, se a elegibilidade ao resgate não estiver clara
- **Corroboração:** `SEM_CORROBORACAO` direta nos materiais técnicos
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA` quanto à dor de encontrabilidade
- **Impacto:** NPS e canal digital prejudicados diretamente; guardrail afetado se a dificuldade virar bloqueio de acesso ao dinheiro
- **Evidência faltante:** fluxo atual, posição do botão, elegibilidade da operação e taxa de abandono

### C11 — Histórico incompleto e insegurança

> “Não consigo ver o histórico de todas as movimentações, o que me deixa inseguro com os meus investimentos.”

- **Natureza:** `OBSERVACAO`, secundariamente `PERCEPCAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `HISTORICO_CONFERENCIA`
- **Dor:** não consegue conferir tudo o que aconteceu e perde segurança
- **Job inferido:** auditar o próprio investimento com registro completo e confiável
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `CORROBORADO` em parte — tabela `MOVIMENTO` tem cliente, conta e cooperativa; API de movimentações é por operação e extratos dependem de e-mail; backlog prevê API de histórico
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA` quanto à lacuna de histórico consolidado
- **Impacto:** guardrail de confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** período, filtros, status das operações e conciliação entre histórico e posição

### C12 — Falta de informação sobre risco

> “Eu queria mais informações sobre o risco de cada investimento, mas o app não oferece esse tipo de dado.”

- **Natureza:** `OBSERVACAO`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ENTENDER`, secundariamente `COMPARAR_DECIDIR`
- **Dor:** não consegue avaliar risco antes de decidir
- **Job inferido:** investir sabendo o que pode dar errado e qual garantia existe
- **Mecanismo primário:** `INFO_PRODUTO`
- **Mecanismo secundário:** `CONDUTA_CONFIANCA`
- **Corroboração:** `CORROBORADO` quanto à ausência na API de títulos disponíveis documentada
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA`
- **Impacto:** guardrail de transparência e conduta prejudicado diretamente; NPS prejudicado diretamente; captação sustentável prejudicada indiretamente
- **Evidência faltante:** definição de risco por produto, garantia aplicável, liquidez e linguagem adequada ao cooperado

### C13 — Salário preso em “CDB 2029”

> “Não consigo tirar meu salário desse CDB 2029”

- **Natureza:** `SINTOMA`, secundariamente `PERCEPCAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `RESGATAR`
- **Dor:** não consegue acessar recurso percebido como salário
- **Job inferido:** recuperar liquidez para despesas essenciais
- **Mecanismo primário:** `INDETERMINADO`
- **Hipóteses alternativas:** `REGRA_ELEGIBILIDADE` por carência/vencimento, `EXECUCAO_ERRO`, `INFO_PRODUTO`, confusão de nomenclatura entre CDB e RDC
- **Corroboração:** `COMPATIVEL` — carência e vencimento existem na base, mas não são bem expostos; erro é genérico
- **Severidade:** `ALTA`
- **Confiança:** `BAIXA` quanto ao mecanismo
- **Impacto:** guardrail de acesso ao dinheiro e confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** produto real, origem do salário, carência, vencimento, tentativa de resgate e orientação recebida na contratação

### C14 — Comparação com aplicativo do Sicoob

> “Copiem o aplicativo do Sicoob, pois lá é bem melhor.”

- **Natureza:** `COMPARACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `INDETERMINADA`
- **Dor:** insatisfação comparativa com a experiência atual, sem detalhe operacional
- **Job inferido:** ter uma experiência digital de investimento percebida como simples e confiável
- **Mecanismo primário:** `INDETERMINADO`
- **Corroboração:** `SEM_CORROBORACAO` quanto à capacidade específica desejada
- **Severidade:** `INDETERMINADA`
- **Confiança:** `BAIXA`
- **Impacto:** NPS prejudicado diretamente como percepção; canal digital prejudicado diretamente; captação apenas indiretamente
- **Evidência faltante:** qual funcionalidade, fluxo ou qualidade do aplicativo de referência é considerada melhor

### C15 — Impossibilidade de movimentar

> “Não consigo movimentar meu dinheiro, o aplicativo é horrível”

- **Natureza:** `SINTOMA`, secundariamente `PERCEPCAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `INDETERMINADA` entre `APLICAR` e `RESGATAR`
- **Dor:** bloqueio amplo de movimentação e forte insatisfação
- **Job inferido:** movimentar o dinheiro pelo canal digital sem depender de ajuda
- **Mecanismo primário:** `INDETERMINADO`
- **Hipóteses alternativas:** `EXECUCAO_ERRO`, `PERFORMANCE_DISPONIBILIDADE`, `REGRA_ELEGIBILIDADE`, `UX_ENCONTRABILIDADE`
- **Corroboração:** `COMPATIVEL` com erros genéricos e baixa performance reconhecidos no enunciado
- **Severidade:** `ALTA`
- **Confiança:** `BAIXA` quanto ao mecanismo
- **Impacto:** guardrail de acesso e confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indireta ou diretamente conforme a movimentação tentada
- **Evidência faltante:** tipo de movimentação, produto, horário, erro, tela e tentativa de suporte

### C16 — Lentidão em horários de pico

> “Todo dia de manhã oou no fim da tarde o app fica lerdo e não consigo consultar meus investimentos em renda fixa”

- **Natureza:** `SINTOMA`, secundariamente `OBSERVACAO`
- **Ator afetado:** `COOPERADO`; secundariamente `SISTEMA_COOPERATIVO`
- **Jornada:** `ACOMPANHAR`
- **Dor:** não consegue consultar investimentos nos horários de uso
- **Job inferido:** consultar posição e rendimento rapidamente quando precisa
- **Mecanismo primário:** `PERFORMANCE_DISPONIBILIDADE`
- **Mecanismo secundário:** `DATA_FRESHNESS_ESTADO`, se houver dado desatualizado associado
- **Corroboração:** `COMPATIVEL` — enunciado reconhece baixa performance em endpoints; cooperativa relata aba indisponível em pico
- **Severidade:** `ALTA` quando impede a consulta
- **Confiança:** `MEDIA` quanto ao mecanismo; `BAIXA` quanto à causa técnica exata
- **Impacto:** NPS e canal digital prejudicados diretamente; confiança prejudicada se o acesso à informação for bloqueado; captação prejudicada indiretamente
- **Evidência faltante:** latência, disponibilidade, erro por endpoint/horário, volume e efeito de cache

### C17 — Rendimento difícil de acompanhar e atualização não imediata

> “Não consigo entender como acompanhar o rendimento dos meus investimentos de renda fixa. As atualizações não são em tempo real.”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`
- **Decomposição:** `C17a` não entende como acompanhar rendimento; `C17b` atualizações não são em tempo real
- **Dor:** não compreende evolução do investimento nem confia no data freshness
- **Job inferido:** acompanhar rendimento com clareza e saber a data-base da informação
- **Mecanismo primário:** `DATA_FRESHNESS_ESTADO`
- **Mecanismos secundários:** `EXPOSICAO_DADO`, `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` — carga D1 reconhecida; APIs expõem bruto sem líquido, juros detalhados ou data-base clara
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital prejudicados diretamente; guardrail de transparência prejudicado se a data-base não for comunicada; captação prejudicada indiretamente
- **Evidência faltante:** frequência real de atualização, data-base exibida, cálculo de rendimento e expectativa criada na contratação

### C18 — Aplicação de sexta invisível no domingo

> “Apliquei o dinheiro na sexta, hoje é domingo e ainda não aparece”

- **Natureza:** `OBSERVACAO`, secundariamente `SINTOMA`
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `ACOMPANHAR`, secundariamente `APLICAR`
- **Dor:** não enxerga o investimento após aplicar
- **Job inferido:** confirmar que o dinheiro foi investido
- **Mecanismo primário:** `DATA_FRESHNESS_ESTADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` a `CORROBORADO` — liquidação até as 17h e carga D1
- **Severidade:** `ALTA`
- **Confiança:** `MEDIA` a `ALTA` quanto à família do mecanismo
- **Impacto:** guardrail de confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** horário da aplicação, estado da operação, regra de fim de semana e previsão comunicada

### C19 — Erro em toda aplicação

> “Nunca apliquei pois toda vez da erro”

- **Natureza:** `SINTOMA`
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `APLICAR`
- **Dor:** nunca conseguiu concluir uma aplicação
- **Job inferido:** investir pelo canal digital sem bloqueio recorrente
- **Mecanismo primário:** `EXECUCAO_ERRO`
- **Hipóteses alternativas:** `REGRA_ELEGIBILIDADE`, saldo, valor mínimo, janela operacional, `PERFORMANCE_DISPONIBILIDADE`, cadastro ou limite
- **Corroboração:** `COMPATIVEL` — API de aplicação retorna erro genérico
- **Severidade:** `ALTA`
- **Confiança:** `BAIXA` quanto à causa exata; `MEDIA` quanto à falha de comunicação do erro
- **Impacto:** captação e canal digital prejudicados diretamente; NPS prejudicado diretamente; guardrail afetado pela ausência de explicação e próximo passo
- **Evidência faltante:** produto, valor, saldo, horário, código real do erro e mensagem exibida

### C20 — Atualização somente no dia seguinte

> “Quando aplico meu dinheiro ele só é atualizado no outro dia”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`, secundariamente `APLICAR`
- **Dor:** posição não reflete a aplicação no mesmo dia
- **Job inferido:** ver a aplicação confirmada e acompanhar a posição atualizada
- **Mecanismo primário:** `DATA_FRESHNESS_ESTADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `CORROBORADO` quanto à carga D1 reconhecida no backlog
- **Severidade:** `ALTA`
- **Confiança:** `ALTA` quanto ao atraso estrutural; `MEDIA` quanto à experiência exata relatada
- **Impacto:** guardrail de confiança prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** estado intermediário exibido, previsão de atualização e diferença entre liquidação e visibilidade

### C21 — Rendimento apenas bruto

> “O aplicativo não me mostra o rendimento líquido, só o bruto. Isso dificulta meu planejamento.”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`, secundariamente `COMPARAR_DECIDIR`
- **Dor:** não sabe quanto efetivamente ganhou ou receberia
- **Job inferido:** planejar com o resultado financeiro real
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `CORROBORADO` — `POSICAO` contém IR, IOF e valor líquido; APIs expõem bruto
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA`
- **Impacto:** guardrail de transparência prejudicado se bruto for percebido como final; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente
- **Evidência faltante:** definição do líquido, data-base e diferença entre realizado e estimativa

### C22 — Dificuldade para comparar produtos

> “Fica difícil comparar diferentes produtos de renda fixa no app. A interface não facilita a visualização.”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `COMPARAR_DECIDIR`
- **Dor:** não consegue comparar alternativas com clareza
- **Job inferido:** escolher produto adequado ao objetivo, prazo e liquidez
- **Mecanismo primário:** `UX_ENCONTRABILIDADE`
- **Mecanismos secundários:** `INFO_PRODUTO`, `EXPOSICAO_DADO`
- **Corroboração:** `COMPATIVEL` — API de títulos disponíveis expõe poucos atributos comparáveis
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital prejudicados diretamente; captação prejudicada diretamente se a comparação impedir a decisão; guardrail afetado se a escolha for mal informada
- **Evidência faltante:** atributos comparados, tela atual, critérios do cooperado e taxa de abandono

### C23 — Apenas ano de vencimento da LCA

> “Só consigo saber o ano de vencimetno da minha LCA”

- **Natureza:** `OBSERVACAO`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ACOMPANHAR`
- **Dor:** não sabe a data completa de vencimento para planejar
- **Job inferido:** saber exatamente quando o investimento vence e quando poderá usar o dinheiro
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `CORROBORADO` — API de detalhes mostra ano no exemplo; tabela `POSICAO` contém data completa
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA`
- **Impacto:** NPS e canal digital prejudicados diretamente; planejamento e reaplicação prejudicados indiretamente
- **Evidência faltante:** exibição de carência, liquidez após carência e alertas associados

### C24 — Sensação de engano e taxas escondidas

> “Fui enganado, todos os produtos são cheios de taxa.”

- **Natureza:** `PERCEPCAO`
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `ENTENDER`, secundariamente `ACOMPANHAR`
- **Dor:** percebe custos como escondidos e perde confiança
- **Job inferido:** saber todos os custos e impostos antes e depois de investir
- **Mecanismo primário:** `CONDUTA_CONFIANCA`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` — APIs documentadas não expõem custos completos nem líquido
- **Severidade:** `ALTA` pela quebra de confiança
- **Confiança:** `ALTA` quanto à percepção; `BAIXA` quanto à existência de cobrança indevida
- **Impacto:** guardrail de transparência e conduta prejudicado diretamente; NPS prejudicado diretamente; captação e canal digital prejudicados indiretamente
- **Evidência faltante:** custos reais, impostos, comunicação na contratação e diferença entre taxa, imposto e rendimento bruto/líquido

### C25 — Custos não visíveis no aplicativo

> “Não consigo saber os custos envolvidos em cada investimento de renda fixa diretamente pelo app.”

- **Natureza:** `OBSERVACAO`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ENTENDER`, secundariamente `COMPARAR_DECIDIR`
- **Dor:** não consegue avaliar custo total antes de decidir
- **Job inferido:** comparar produtos pelo resultado líquido e transparente
- **Mecanismo primário:** `INFO_PRODUTO`
- **Mecanismos secundários:** `CONDUTA_CONFIANCA`, `EXPOSICAO_DADO`
- **Corroboração:** `CORROBORADO` quanto à ausência de custos nas APIs documentadas
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA`
- **Impacto:** guardrail de transparência prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação sustentável prejudicada indiretamente
- **Evidência faltante:** lista de custos por produto, impostos, taxas da cooperativa e forma de apresentação

### C26 — Falta de explicações claras

> “Faltam explicações claras sobre cada produto de investimento.”

- **Natureza:** `OBSERVACAO`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Ator afetado:** `COOPERADO`
- **Jornada:** `ENTENDER`
- **Dor:** não compreende os produtos para decidir com segurança
- **Job inferido:** entender RDC, LCI e LCA em linguagem simples antes de investir
- **Mecanismo primário:** `INFO_PRODUTO`
- **Mecanismo secundário:** `CONDUTA_CONFIANCA`
- **Corroboração:** `COMPATIVEL` — APIs expõem atributos técnicos limitados e não documentam conteúdo explicativo
- **Severidade:** `MEDIA`
- **Confiança:** `ALTA` quanto à lacuna percebida
- **Impacto:** guardrail de transparência prejudicado diretamente; NPS e canal digital prejudicados diretamente; captação prejudicada indiretamente ou por decisão mal informada
- **Evidência faltante:** conteúdo atual, linguagem, testes de compreensão e diferenças por produto

---

## 4. Classificação das sugestões das cooperativas

### S01 — Recomendações de produtos

> “Falta recomendações dos produtos de investimentos”

- **Natureza:** `SUGESTAO_OPERACIONAL`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERATIVA_SINGULAR` e, indiretamente, `COOPERADO`
- **Jornada:** `DESCOBRIR`, secundariamente `COMPARAR_DECIDIR`
- **Dor:** não evidenciada diretamente; hipótese de dificuldade de escolha ou orientação
- **Job inferido:** ajudar o cooperado a escolher produto adequado com responsabilidade
- **Mecanismo primário:** `INFO_PRODUTO`
- **Mecanismo secundário:** `CONDUTA_CONFIANCA`
- **Corroboração:** `SEM_CORROBORACAO` direta quanto à demanda ou efeito
- **Severidade:** `INDETERMINADA` como dor; risco relevante se houver recomendação sem suitability
- **Confiança:** `BAIXA` quanto à dor subjacente
- **Impacto:** captação pode ser favorecida no curto prazo; guardrail pode ser prejudicado sem adequação ao perfil; NPS e canal digital têm efeito ambíguo
- **Evidência faltante:** perfil, objetivo, prazo, conhecimento, regra de suitability e métrica de adequação

### S02 — Rentabilidade percentual

> “Rentabilidade % dos investimentos”

- **Natureza:** `SUGESTAO_OPERACIONAL`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `ACOMPANHAR`, secundariamente `COMPARAR_DECIDIR`
- **Dor inferida:** dificuldade para avaliar desempenho do investimento
- **Job inferido:** entender quanto o investimento rendeu em termos comparáveis
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` — posição expõe valor aplicado e bruto, mas não rentabilidade percentual nem líquido
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital favorecidos se a informação for clara; captação afetada indiretamente pela confiança e comparação
- **Evidência faltante:** definição de rentabilidade bruta/líquida, período, data-base e tratamento de aportes/resgates parciais

### S03 — Tesouro Direto

> “Disponibilizar Tesouro Direto”

- **Natureza:** `PEDIDO_PRATELEIRA`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERATIVA_SINGULAR` como solicitante; `COOPERADO` como possível beneficiário indireto
- **Jornada:** `FORA_DA_JORNADA_ATUAL`
- **Dor:** não evidenciada diretamente
- **Job inferido:** ampliar alternativas e reter recursos do cooperado no sistema
- **Mecanismo primário:** `DESENHO_ECONOMICO_PRATELEIRA`
- **Corroboração:** `SEM_CORROBORACAO` quanto à demanda e ao impacto
- **Severidade:** `INDETERMINADA` como dor da jornada atual
- **Confiança:** `ALTA` quanto à natureza do pedido; `BAIXA` quanto ao impacto
- **Impacto:** captação ambígua, pois pode reter o cooperado e também desviar recursos da captação própria da singular; guardrail exige suitability, custódia, liquidez e marcação a mercado bem comunicadas
- **Evidência faltante:** demanda, custo, modelo de distribuição, efeito em funding e capacidade

### S04 — Reclamação no BACEN por invisibilidade

> “O cooperado abriu reclamação no BACEN pois não conseguia visualizar os investimentos no dia que investiu”

- **Natureza:** `INCIDENTE_RISCO`, secundariamente `OBSERVACAO`
- **Fonte:** Cooperativa
- **Ator afetado:** `MULTIPLOS`
- **Jornada:** `ACOMPANHAR`, secundariamente `SUPORTE_RECLAMACAO`
- **Dor:** cooperado não visualizou o investimento no dia da aplicação e escalou para reclamação regulatória
- **Job inferido:** confirmar a aplicação com segurança
- **Mecanismo primário:** `DATA_FRESHNESS_ESTADO`
- **Mecanismo secundário:** `OPERACAO_ATENDIMENTO`
- **Corroboração:** `COMPATIVEL` a `CORROBORADO` — liquidação até as 17h, carga D1 e relatos semelhantes
- **Severidade:** `ALTA`
- **Confiança:** `MEDIA` a `ALTA` quanto à família do mecanismo
- **Impacto:** guardrail de confiança, conduta e supervisão prejudicado diretamente; NPS e canal digital prejudicados diretamente; operação da cooperativa sobrecarregada
- **Evidência faltante:** linha do tempo, comunicação, suporte, causa técnica e desfecho

### S05 — Letra Financeira

> “Disponibilização de LF”

- **Natureza:** `PEDIDO_PRATELEIRA`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERATIVA_SINGULAR` como solicitante; cooperados de maior ticket como possíveis beneficiários
- **Jornada:** `FORA_DA_JORNADA_ATUAL`
- **Dor:** não evidenciada diretamente
- **Job inferido:** ampliar captação de longo prazo e oferta para perfis específicos
- **Mecanismo primário:** `DESENHO_ECONOMICO_PRATELEIRA`
- **Corroboração:** `SEM_CORROBORACAO` quanto à demanda e adequação
- **Severidade:** `INDETERMINADA` como dor da jornada atual
- **Confiança:** `ALTA` quanto à natureza do pedido; `BAIXA` quanto ao impacto
- **Impacto:** captação pode ser favorecida em segmento específico; guardrail exige atenção a valor mínimo elevado, prazo longo, ausência de resgate antecipado e garantia limitada ou inexistente conforme modalidade
- **Evidência faltante:** demanda, perfil, ticket, liquidez, risco, funding e capacidade operacional

### S06 — Histórico de resgates

> “Evoluir o app para mostrar o histórico de resgates”

- **Natureza:** `SUGESTAO_OPERACIONAL`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `HISTORICO_CONFERENCIA`
- **Dor inferida:** dificuldade para conferir resgates realizados
- **Job inferido:** comprovar movimentações e acompanhar saídas do investimento
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` — movimentações existem por operação; histórico consolidado está no backlog
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** guardrail de confiança favorecido; NPS e canal digital favorecidos; atendimento da cooperativa pode ser reduzido
- **Evidência faltante:** escopo do histórico, filtros, status, comprovantes e conciliação

### S07 — Agendamento de movimentações

> “Funcionalidade de agendamento de movimentações”

- **Natureza:** `SUGESTAO_OPERACIONAL`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `INDETERMINADA` entre `APLICAR` e `RESGATAR`
- **Dor inferida:** dificuldade para movimentar no momento desejado ou dentro da janela operacional
- **Job inferido:** programar aplicação ou resgate sem depender de ação manual no horário exato
- **Mecanismo primário:** `REGRA_ELEGIBILIDADE`
- **Mecanismos secundários:** `OPERACAO_ATENDIMENTO`, `EXECUCAO_ERRO`
- **Corroboração:** `COMPATIVEL` — liquidação até as 17h e cancelamento com janela indicam restrições temporais
- **Severidade:** `INDETERMINADA`
- **Confiança:** `BAIXA` quanto à dor subjacente
- **Impacto:** canal digital e captação podem ser favorecidos; guardrail exige clareza sobre execução futura, saldo, carência, cancelamento e falha
- **Evidência faltante:** tipo de movimentação, demanda, regra de execução, saldo futuro e tratamento de erro

### S08 — Aba de investimentos indisponível em pico

> “A aba de investimentos não funciona nos horários de pico”

- **Natureza:** `OBSERVACAO`, secundariamente `SINTOMA`
- **Fonte:** Cooperativa
- **Ator afetado:** `MULTIPLOS`
- **Jornada:** `ACOMPANHAR`
- **Dor:** cooperados não acessam investimentos em horários de maior uso
- **Job inferido:** consultar e movimentar investimentos com disponibilidade confiável
- **Mecanismo primário:** `PERFORMANCE_DISPONIBILIDADE`
- **Corroboração:** `COMPATIVEL` — enunciado reconhece baixa performance; cooperado relata lentidão em pico
- **Severidade:** `ALTA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital prejudicados diretamente; confiança prejudicada; operação da cooperativa sobrecarregada por contatos e reclamações
- **Evidência faltante:** disponibilidade, latência, erro, capacidade, endpoints afetados e efeito de cache

### S09 — Resgate automático

> “Funcionalidade para resgate automático”

- **Natureza:** `SUGESTAO_OPERACIONAL`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `RESGATAR`
- **Dor inferida:** necessidade de liquidez automática ou gestão de saldo sem ação manual
- **Job inferido:** ter dinheiro disponível quando necessário, sem monitorar manualmente o investimento
- **Mecanismo primário:** `OPERACAO_ATENDIMENTO`
- **Mecanismos secundários:** `REGRA_ELEGIBILIDADE`, `CONDUTA_CONFIANCA`
- **Corroboração:** `SEM_CORROBORACAO` direta quanto à demanda e regra desejada
- **Severidade:** `INDETERMINADA`
- **Confiança:** `BAIXA` quanto à dor subjacente
- **Impacto:** canal digital pode ser favorecido; captação pode ser prejudicada se estimular saídas; guardrail exige autorização clara, carência, imposto, saldo mínimo e prevenção de resgate indesejado
- **Evidência faltante:** gatilho do resgate, produto elegível, autorização, limites, impostos e comunicação

### S10 — Comparação com CDI

> “Comparar a rentabilidade com o CDI”

- **Natureza:** `SUGESTAO_OPERACIONAL`, secundariamente `PEDIDO_FUNCIONALIDADE`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERADO`; secundariamente `COOPERATIVA_SINGULAR`
- **Jornada:** `COMPARAR_DECIDIR`, secundariamente `ACOMPANHAR`
- **Dor inferida:** dificuldade para avaliar se o rendimento é bom em relação a uma referência
- **Job inferido:** comparar desempenho e decidir manter, aplicar mais ou resgatar
- **Mecanismo primário:** `EXPOSICAO_DADO`
- **Mecanismo secundário:** `INFO_PRODUTO`
- **Corroboração:** `COMPATIVEL` — APIs expõem indexador e percentual, mas não rentabilidade realizada comparada
- **Severidade:** `MEDIA`
- **Confiança:** `MEDIA`
- **Impacto:** NPS e canal digital favorecidos se a comparação for líquida e com período claro; captação afetada indiretamente
- **Evidência faltante:** rentabilidade bruta/líquida, período, série do CDI, aportes e resgates parciais

### S11 — Novos fundos

> “Liberação de novos fundos”

- **Natureza:** `PEDIDO_PRATELEIRA`
- **Fonte:** Cooperativa
- **Ator afetado:** `COOPERATIVA_SINGULAR` como solicitante; `COOPERADO` como possível beneficiário indireto
- **Jornada:** `FORA_DA_JORNADA_ATUAL`
- **Dor:** não evidenciada diretamente
- **Job inferido:** ampliar alternativas de investimento e retenção
- **Mecanismo primário:** `DESENHO_ECONOMICO_PRATELEIRA`
- **Corroboração:** `SEM_CORROBORACAO` quanto à demanda, adequação e impacto
- **Severidade:** `INDETERMINADA` como dor da jornada atual
- **Confiança:** `ALTA` quanto à natureza do pedido; `BAIXA` quanto ao impacto
- **Impacto:** captação ambígua e possível desvio da captação própria; guardrail exige suitability, risco, liquidez, taxas, garantia e regulação aplicável a fundos
- **Evidência faltante:** tipos de fundos, demanda, perfil, custos, risco, distribuição e capacidade

---

## 5. Síntese quantitativa descritiva

As contagens abaixo descrevem apenas o corpus analisado. Elas não estimam prevalência na base de cooperados.

### 5.1 Mecanismo primário — cooperados

| Mecanismo primário | Itens | Leitura |
|---|---:|---|
| `INFO_PRODUTO` | 5 de 26 | Produto, risco, custo e explicação insuficientes |
| `EXPOSICAO_DADO` | 4 de 26 | Dado existe ou é derivável, mas não chega ao canal de forma útil |
| `DATA_FRESHNESS_ESTADO` | 4 de 26 | Posição atrasada, invisível ou sem estado claro |
| `INDETERMINADO` | 4 de 26 | Quatro itens indeterminados, três graves e um de severidade indeterminada |
| `UX_ENCONTRABILIDADE` | 3 de 26 | Filtros, botão de resgate e comparação visual |
| `EXECUCAO_ERRO` | 2 de 26 | Erro recorrente em aplicação e resgate |
| `DESENHO_ECONOMICO_PRATELEIRA` | 2 de 26 | Valor mínimo como barreira |
| `PERFORMANCE_DISPONIBILIDADE` | 1 de 26 | Lentidão em pico |
| `CONDUTA_CONFIANCA` | 1 de 26 | Percepção de taxas escondidas como mecanismo primário |
| **Total** | **26** |  |

O agrupamento `INFO_PRODUTO + EXPOSICAO_DADO + DATA_FRESHNESS_ESTADO` soma **13 de 26** (5 + 4 + 4). É um grupo de causas de três mecanismos, nenhum dominante isolado — o maior, `INFO_PRODUTO`, tem 5 de 26, e `INDETERMINADO` (4) empata com os outros dois. Ele não deve ser lido como maioria de um mecanismo só.

**Sensibilidade:** três itens do agrupamento são contestáveis — C09 (confiança baixa, recodificável para `INDETERMINADO`), C01 (pedido de simulador, lido como informação de produto) e C04 (alerta de vencimento, capacidade nova lida como exposição de dado). Recodificando os três para fora do agrupamento, ele cai para **10 de 26** e a “maioria” desaparece. A conclusão qualitativa — falta representação confiável, compreensível e com data freshness conhecido do investimento no canal — se sustenta, nesse cenário, pela corroboração técnica independente da contagem: líquido, IR, IOF, vencimento completo e fim de carência existem em `POSICAO` e não nas APIs; a carga de saldo é D1; aplicação e resgate retornam `ERRO_GENERICO`; e houve reclamação no BACEN por invisibilidade (S04). As contagens oficiais da tabela não mudam; o que muda é o peso que se pode dar ao número.

### 5.2 Etapa primária da jornada — cooperados

| Etapa | Itens |
|---|---:|
| `ACOMPANHAR` | 9 de 26 |
| `RESGATAR` | 5 de 26 |
| `APLICAR` | 4 de 26 |
| `ENTENDER` | 4 de 26 |
| `HISTORICO_CONFERENCIA` | 1 de 26 |
| `COMPARAR_DECIDIR` | 1 de 26 |
| `INDETERMINADA` | 2 de 26 |
| **Total** | **26** |

A jornada quebra antes, durante e depois da aplicação. Contudo, o maior peso está no pós-aplicação: acompanhar e resgatar somam **14 de 26**. As quatro etapas mais recorrentes (acompanhar, resgatar, aplicar e entender) somam 22 de 26; completam o corpus histórico/conferência (1), comparar/decidir (1) e etapa indeterminada (2).

### 5.3 Severidade — cooperados

| Severidade | Itens |
|---|---:|
| `ALTA` | 10 de 26 |
| `MEDIA` | 14 de 26 |
| `BAIXA` | 1 de 26 |
| `INDETERMINADA` | 1 de 26 |
| **Total** | **26** |

As dores de severidade alta envolvem bloqueio de movimentação, invisibilidade do dinheiro, erro recorrente, lentidão que impede consulta e quebra forte de confiança.

### 5.4 Mecanismo primário — cooperativas

| Mecanismo primário | Itens | Leitura |
|---|---:|---|
| `EXPOSICAO_DADO` | 3 de 11 | Rentabilidade, histórico e comparação com CDI |
| `DESENHO_ECONOMICO_PRATELEIRA` | 3 de 11 | Tesouro Direto, LF e novos fundos |
| `INFO_PRODUTO` | 1 de 11 | Recomendação de produtos |
| `DATA_FRESHNESS_ESTADO` | 1 de 11 | Reclamação no BACEN por invisibilidade |
| `REGRA_ELEGIBILIDADE` | 1 de 11 | Agendamento de movimentações |
| `PERFORMANCE_DISPONIBILIDADE` | 1 de 11 | Aba indisponível em pico |
| `OPERACAO_ATENDIMENTO` | 1 de 11 | Resgate automático |
| **Total** | **11** |  |

Nas cooperativas, há duas leituras simultâneas: uma parte aponta para informação, dado e disponibilidade da jornada atual; outra parte pede ampliação de prateleira. Só dois itens são observação de dor (S04, reclamação no BACEN, e S08, indisponibilidade em pico); os demais nove são pedidos, dos quais qualquer dor é inferida, não evidenciada (ver seção 8.3).

---

## 6. Síntese por jornada

### 6.1 Entender

Os cooperados relatam falta de explicações claras, risco, custos e informações para investir. O problema não é apenas ausência de texto: é ausência de informação decisória no momento certo.

Perguntas sem resposta clara incluem:

- O que é RDC, LCI e LCA?
- Qual é o risco e qual garantia existe?
- Qual é a carência e quando posso resgatar?
- Quanto recebo líquido?
- Quais custos e impostos incidem?
- Como comparo produtos com prazos e tributações diferentes?

Sem essas respostas, a captação pode até acontecer, mas com risco de contratação mal compreendida e frustração posterior.

### 6.2 Aplicar

A aplicação sofre com confusão, demora, erro recorrente e valor mínimo. Há, portanto, três barreiras distintas:

1. **Barreira cognitiva:** não entender o processo e o produto;
2. **Barreira operacional/técnica:** erro sem explicação;
3. **Barreira econômica:** ticket mínimo incompatível com o valor disponível.

Tratar essas barreiras como se fossem uma só levaria a uma solução incompleta.

### 6.3 Acompanhar

É a etapa mais recorrente. O cooperado quer saber:

- se a aplicação foi confirmada;
- onde o dinheiro está;
- quanto vale hoje;
- quanto rendeu bruto e líquido;
- qual é a data-base da informação;
- quando vence;
- quando termina a carência;
- como o desempenho se compara ao CDI.

Hoje, os relatos indicam atraso, invisibilidade, bruto sem líquido, vencimento apenas por ano e dificuldade de acompanhar rendimento. Isso transforma o canal digital em fonte de incerteza, quando ele deveria ser fonte de confirmação.

### 6.4 Resgatar

O resgate concentra dores de severidade alta: erro, dinheiro percebido como preso, salário inacessível e botão não encontrado. Nem todas têm a mesma causa.

A análise separa:

- regra legítima mal comunicada, como carência;
- erro de execução sem diagnóstico;
- dificuldade de encontrar a ação;
- falta de simulação do impacto;
- expectativa de liquidez incompatível com o produto contratado.

Essa separação é decisiva porque “liberar resgate” nem sempre é a resposta correta. Em alguns casos, a resposta é explicar elegibilidade, mostrar data de liberação, simular líquido e oferecer próximo passo seguro.

### 6.5 Histórico e conferência

Histórico incompleto gera insegurança. O cooperado não quer apenas ver saldo; quer reconstruir o que aconteceu. A cooperativa também pede histórico de resgates, reforçando que o registro consolidado é uma necessidade dos dois lados.

### 6.6 Fora da jornada atual

Tesouro Direto, LF e novos fundos pertencem à discussão de prateleira. Eles não devem ser misturados às dores da jornada atual de RDC, LCI e LCA. Sua avaliação exige demanda, suitability, risco, liquidez, custo, funding e capacidade.

---

## 7. Síntese por mecanismo

### 7.1 Informação de produto insuficiente

Itens primários: C01, C05, C12, C25 e C26. Também aparece como mecanismo secundário em vários outros.

A lacuna inclui risco, custo, explicação do produto, impacto de resgate antecipado e critérios de decisão. O efeito mais grave não é apenas abandono; é contratação sem compreensão suficiente, com frustração e percepção de engano depois.

### 7.2 Dado existente, mas não exposto

Itens primários: C04, C11, C21 e C23. Nas cooperativas: S02, S06 e S10.

A tabela `POSICAO` contém vencimento completo, fim de carência, juros, IR, IOF e valor líquido. A tabela `MOVIMENTO` permite, em tese, histórico consolidado. As APIs documentadas expõem um subconjunto menor, centrado em valor bruto e poucos atributos.

Isso sugere que parte relevante da solução pode estar em contrato de API, semântica do dado e apresentação, não necessariamente em criar dado novo. Ainda assim, é preciso validar qualidade, cálculo, data-base e consistência.

### 7.3 Data freshness e estado da operação

Itens primários: C09, C17, C18 e C20. Nas cooperativas: S04.

Liquidação até as 17h e carga D1 criam um intervalo entre ação do cooperado e visibilidade da posição. Quando esse intervalo não é representado como estado acompanhável, o cooperado interpreta ausência de atualização como desaparecimento do dinheiro.

O problema, portanto, tem duas dimensões:

1. **Data freshness** da base e da posição — há quanto tempo o dado foi atualizado, medido pela idade/defasagem do dado;
2. **Comunicação do estado** enquanto a operação ainda não aparece como posição final.

Mesmo que D0 seja desejável, estado claro pode reduzir ansiedade e reclamação antes da eliminação completa do atraso.

### 7.4 Quatro itens indeterminados, três graves

Itens primários: C06, C13, C14 e C15.

Esses itens não devem ser descartados por ambiguidade. Três deles (C06, C13 e C15) têm severidade alta e indicam bloqueio percebido de acesso ou movimentação; o quarto (C14, comparação com outro aplicativo) tem severidade indeterminada e não detalha mecanismo. Os materiais não permitem afirmar se a causa é carência, erro, interface, performance ou comunicação.

A consequência metodológica é clara: antes de prometer uma solução única para “dinheiro preso”, é preciso instrumentar erro, elegibilidade e estado para diagnosticar motivos reais.

### 7.5 Encontrabilidade e comparação

Itens primários: C02, C10 e C22.

Filtros, botão de resgate e comparação visual são problemas de interface, mas não devem ser reduzidos a estética. Eles afetam sucesso da tarefa, autonomia digital e confiança.

### 7.6 Execução e tratamento de erro

Itens primários: C03 e C19.

O erro recorrente em aplicação e resgate é agravado por `ERRO_GENERICO`. Sem código semântico, motivo e próximo passo, o cooperado não sabe se deve corrigir valor, aguardar carência, tentar depois ou buscar suporte.

Melhorar performance sem melhorar semântica de erro pode deixar o sistema mais rápido, mas igualmente opaco.

### 7.7 Valor mínimo e desenho econômico

Itens primários: C07 e C08.

O mínimo de R$ 1.000 aparece como barreira de entrada. A decisão de reduzir ticket não é apenas de interface; envolve funding, custo operacional, segmentação, risco de pulverização e estratégia de captação.

Ainda assim, ignorar a barreira pode comprometer captação e adoção digital de cooperados com valores menores.

### 7.8 Performance e disponibilidade

Item primário entre cooperados: C16. Entre cooperativas: S08.

A convergência entre os dois corpora e o reconhecimento no enunciado tornam performance um mecanismo real. O cuidado é não tratar cache como solução completa: cache pode acelerar resposta, mas também pode entregar dado desatualizado mais rápido se data freshness e invalidação não forem tratados.

### 7.9 Conduta e confiança

Item primário: C24. Como consequência, confiança aparece em muitos itens.

A percepção de taxas escondidas mostra que transparência não é apenas requisito regulatório; é condição para NPS, permanência e captação sustentável. Recomendação de produtos, novos fundos, LF e Tesouro Direto também exigem cuidado de suitability e comunicação de risco.

---

## 8. Comparação entre cooperados e cooperativas

### 8.1 Convergências

| Tema | Cooperados | Cooperativas | Força da convergência | Leitura |
|---|---|---|---|---|
| Invisibilidade/data freshness | C09, C17, C18, C20 | S04 | Forte | Mesmo mecanismo dos dois lados, com risco regulatório |
| Performance em pico | C16 | S08 | Forte | Problema reconhecido dos dois lados |
| Histórico | C11 | S06 | Média | Conferência e confiança; S06 pede só histórico de resgates, escopo menor que o de C11 |
| Rentabilidade e comparação | C17, C21, C22 | S02, S10 | Média | Falta de leitura financeira útil; C17 também envolve expectativa de atualização em tempo real, a calibrar com data-base |
| Informação para decidir | C05, C12, C25, C26 | S01 | Fraca | Não é o mesmo mecanismo: cooperado pede clareza sobre o produto; cooperativa pede recomendação, que exige suitability e pode tensionar guardrails |

### 8.2 Divergências e tensões

- Cooperados falam principalmente de dor vivida: erro, invisibilidade, falta de informação e dificuldade de resgatar;
- Cooperativas misturam dor observada, melhoria de jornada e expansão de prateleira;
- Recomendação de produtos pode ser lida pela cooperativa como ajuda comercial, mas pelo cooperado pode virar risco se não houver suitability;
- Tesouro Direto, LF e novos fundos podem reter recursos no sistema, mas também podem desviar captação da singular e consumir capacidade do trimestre;
- Resgate automático e agendamento podem aumentar conveniência, mas criam riscos de autorização, imposto, carência e execução indevida.

### 8.3 Dores principais por ator

**Cooperados:**

1. Não enxergar ou não confiar na posição após aplicar;
2. Não entender produto, risco, custo, carência e líquido;
3. Não conseguir aplicar ou resgatar sem erro ou bloqueio percebido;
4. Não acompanhar rendimento, vencimento e histórico;
5. Enfrentar lentidão, interface pouco encontrável e valor mínimo alto.

**Cooperativas singulares — dor evidenciada** (observação registrada no corpus; só 2 dos 11 itens):

1. Reclamação no BACEN porque o cooperado não visualizou o investimento no dia da aplicação (S04) — o retrabalho e o risco de conduta dela decorrentes são consequência direta registrada;
2. Indisponibilidade da aba de investimentos em horários de pico (S08).

**Cooperativas singulares — demanda inferida** (inferência a partir de pedidos; os outros 9 itens são pedidos, não relatos de dor, e pedido não é dor evidenciada):

3. *[Inferência]* Não ter, no canal, rentabilidade percentual, histórico de resgates e comparação com CDI para orientar o cooperado (a partir de S02, S06 e S10);
4. *[Inferência]* Buscar ampliação de prateleira para competir, reter recursos e captar (a partir de S03, S05 e S11);
5. *[Inferência]* Equilibrar captação própria, retenção no sistema, suitability e capacidade operacional ao pedir recomendação, agendamento e resgate automático (a partir de S01, S07 e S09).

A distinção importa para priorizar: S04 e S08 corroboram dores da jornada atual; os pedidos indicam onde as singulares veem oportunidade ou conveniência, mas não provam, por si sós, a dor que os motivaria.

---

## 9. Relação com guardrails e metas

### 9.1 Guardrails

Os guardrails mais afetados são:

- **Acesso ao próprio dinheiro:** C03, C06, C13, C15 e C19;
- **Confiança na posição:** C09, C11, C17, C18, C20 e S04;
- **Transparência de risco e custo:** C12, C24, C25 e C26;
- **Conduta e suitability:** S01, S03, S05 e S11 como riscos de solução, não necessariamente dores atuais;
- **Supervisão e reclamação:** S04.

Uma solução que aumente captação sem tratar esses guardrails tende a produzir detratores e risco operacional.

### 9.2 NPS 90

O NPS é afetado diretamente por bloqueio, invisibilidade, erro, lentidão e falta de informação. Como a meta é 90, não basta melhorar média de satisfação; é preciso reduzir causas estruturais de detração.

Os mecanismos mais incompatíveis com NPS 90 são aqueles que geram sensação de perda de controle sobre o dinheiro.

### 9.3 Captação de renda fixa +10%

A captação é afetada por caminhos diferentes:

- **Diretamente:** erro ao aplicar, valor mínimo, confusão no processo e dificuldade de comparar;
- **Indiretamente:** invisibilidade após aplicar, falta de líquido, histórico incompleto e perda de confiança;
- **Ambiguamente:** Tesouro Direto, LF e novos fundos, que podem reter o cooperado no sistema, mas também desviar funding da singular.

Captação sustentável exige compreensão do produto e confiança pós-aplicação, não apenas conversão inicial.

### 9.4 Canais digitais +25%

O uso digital depende de sucesso repetível da jornada. Se aplicar gera invisibilidade, resgatar gera erro e acompanhar gera dúvida, o cooperado tende a buscar agência, suporte ou outro aplicativo.

A adoção digital, portanto, não deve ser medida só por acesso ou tentativa. Ela precisa representar tarefa concluída com confiança.

---

## 10. Hipóteses de problema raiz

### 10.1 Hipótese principal

> **A experiência de renda fixa falha porque o canal digital não entrega uma representação confiável, atualizada e compreensível do investimento. Informações essenciais de produto, posição, líquido, vencimento, carência, histórico e estado da operação estão ausentes, atrasadas, pouco expostas ou comunicadas de forma genérica. Como consequência, o cooperado não entende o que contratou, não confirma o que aconteceu, não sabe quanto tem e não sabe por que não consegue movimentar.**

Essa hipótese explica:

- falta de explicações, risco e custos;
- rendimento apenas bruto;
- vencimento apenas por ano;
- histórico incompleto;
- aplicação invisível e atualização no dia seguinte;
- sensação de dinheiro preso quando carência e estado não são visíveis;
- percepção de taxas escondidas;
- reclamação no BACEN;
- pedidos de rentabilidade percentual e comparação com CDI.

### 10.2 Hipóteses concorrentes ou complementares

#### Hipótese A — Performance e disponibilidade são o gargalo principal

Sustentada por C16, S08 e pelo enunciado. Explica lentidão e indisponibilidade em pico, mas não explica falta de líquido, vencimento incompleto, custos invisíveis, histórico incompleto e invisibilidade por D1.

#### Hipótese B — Erros de execução são o gargalo principal

Sustentada por C03, C15 e C19. Explica bloqueio de aplicação/resgate, mas os materiais não revelam causa dos erros nem explicam as dores de informação e acompanhamento.

#### Hipótese C — Desenho econômico e prateleira limitam a captação

Sustentada por C07, C08, S03, S05 e S11. Explica barreira de ticket e desejo de novos produtos, mas não explica a insatisfação de quem já investiu e não consegue acompanhar ou resgatar.

#### Hipótese D — Interface pouco encontrável é o gargalo principal

Sustentada por C02, C10 e C22. Explica filtros, botão e comparação, mas não explica dado atrasado, erro genérico, líquido ausente e reclamação regulatória.

### 10.3 Teste de sensibilidade

O teste relevante é recodificar itens **de dentro** do agrupamento, não remover itens de fora dele. Recodificando os três itens contestáveis — C09 para `INDETERMINADO`, C01 como pedido de simulador fora de `INFO_PRODUTO` e C04 como capacidade nova de alerta fora de `EXPOSICAO_DADO` —, o agrupamento informação/exposição/data freshness cai de 13 para **10 de 26**: deixa de ser metade do corpus e nenhum mecanismo isolado passa a dominar. A conclusão qualitativa se sustenta mesmo assim, mas por outra base: a corroboração técnica (campos em `POSICAO` ausentes das APIs, carga D1, `ERRO_GENERICO`, reclamação no BACEN em S04), não pela contagem. É essa corroboração — e não o 13/26 — que deve carregar a decisão.

Se os pedidos de prateleira das cooperativas forem removidos da contagem de dores, a convergência entre cooperados e cooperativas fica ainda mais clara em data freshness, performance, histórico e rentabilidade.

Se apenas itens com corroboração técnica forte forem considerados, permanecem líquido ausente, vencimento incompleto, histórico consolidado, carga D1, erro genérico e valor mínimo exemplificado. A hipótese principal continua de pé, embora com menor alcance.

---

## 11. Relação com o backlog trimestral

O backlog já planejado contém itens relevantes, mas a classificação mostra lacunas e dependências.

| Item do backlog | Dores relacionadas | Leitura da análise |
|---|---|---|
| Evolução da API de aplicação e resgate para performance | C03, C15, C19, C16, S08 | Necessário, mas insuficiente se erro continuar genérico e elegibilidade invisível |
| API de histórico de movimentações | C11, S06 | Ataca confiança e conferência; precisa de status e conciliação |
| Carga de saldo em D0 | C09, C17, C18, C20, S04 | Ataca data freshness; ainda exige estado intermediário e comunicação de liquidação |
| Controle de margem de renda variável para auditoria | Fora das dores de renda fixa | Guardrail de conformidade; não deve ser tratado como item comum sem discutir prazo e consequência |
| API de simulador de investimento | C01, C22, S02, S10 | Útil se usar líquido, carência, imposto e premissas claras; perigoso se simular com dado incompleto |
| Cache para APIs de consulta | C16, S08 | Pode melhorar performance; pode piorar percepção se acelerar dado desatualizado sem data-base e invalidação |

Lacunas não explicitadas no backlog:

- exposição de valor líquido, IR, IOF, juros, vencimento completo e fim de carência;
- estado acompanhável da operação entre aplicação, liquidação e visibilidade;
- códigos de erro semânticos com motivo e próximo passo;
- conteúdo de produto sobre risco, custo, garantia, liquidez e carência;
- comparação padronizada entre RDC, LCI e LCA;
- alertas de vencimento e fim de carência;
- encontrabilidade do resgate e filtros de acompanhamento;
- revisão do valor mínimo e estratégia de ticket;
- instrumentação de erro, abandono, latência, reclamação e sucesso da tarefa.

Essa leitura não ordena o backlog ainda. Ela apenas mostra que executar o backlog atual sem tratar exposição, estado e semântica de erro pode deixar intacta parte central da dor.

---

## 12. Evidências faltantes

Para transformar hipótese em decisão com maior segurança, seriam necessárias evidências como:

- volume de aplicações, resgates e consultas por produto, cooperativa, canal e horário;
- taxa de erro por código real, etapa e motivo;
- funil de aplicação e resgate, com abandono por tela;
- latência e disponibilidade por endpoint;
- tempo entre aplicação, liquidação, carga e visibilidade;
- reclamações por tema, cooperativa e desfecho;
- NPS atual de renda fixa e renda variável, com amostra e verbatins;
- captação bruta e líquida por produto, ticket e canal;
- uso atual de canais digitais e migração para agência/suporte;
- distribuição de saldos e demanda por tickets menores;
- regras completas de carência, liquidez, resgate parcial e custos por produto;
- prazo e consequência do ponto de auditoria externa;
- esforço, dependências e risco dos itens do backlog.

Na ausência dessas evidências, a análise deve declarar incerteza e propor instrumentação e validação, em vez de apresentar contagens qualitativas como prevalência.

---

## 13. Conclusão da análise

A classificação completa sustenta três conclusões principais.

Primeiro, a concentração recorrente de dores está no grupo de causas de **informação, exposição de dado e data freshness e estado** (13 de 26 na codificação oficial; 10 de 26 recodificando os itens contestáveis C09, C01 e C04 — a conclusão se apoia na corroboração técnica, não na maioria). O cooperado não recebe, no canal digital, uma visão suficientemente clara, atualizada e confiável do investimento.

Segundo, há dores graves de **bloqueio e erro** cuja causa exata ainda não pode ser afirmada. Elas exigem diagnóstico por instrumentação e melhor semântica de erro, não apenas promessa genérica de performance.

Terceiro, pedidos de **prateleira** não devem ser confundidos com solução para a jornada atual. Tesouro Direto, LF e novos fundos podem fazer parte de uma estratégia futura, mas não corrigem invisibilidade, atraso, falta de líquido, histórico incompleto e erro genérico em RDC, LCI e LCA.

A próxima etapa é analisar restrições técnicas e operacionais, gerar soluções candidatas e escolher uma única solução priorizada com critérios explícitos, guardrails, validação e trade-off de backlog.
