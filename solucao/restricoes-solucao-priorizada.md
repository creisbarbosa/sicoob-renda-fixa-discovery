# Restrições e solução priorizada

> **Antes de ler:** Este documento responde a duas perguntas: o que limita a solução (regras, sistemas, pessoas) e, dentro desses limites, qual das alternativas vale a pena fazer primeiro. A escolha final está na seção de decisão; o restante mostra como se chegou a ela. Termos técnicos estão explicados no [glossário](../entrega/glossario.md).

## Case de Analista de Produtos Sênior (Investimentos) — renda fixa em sistema cooperativo

Este documento analisa as restrições técnicas, operacionais, regulatórias e de capacidade do case e, a partir delas, compara soluções candidatas para escolher **uma única solução priorizada**.

A decisão não parte de uma funcionalidade isolada. Ela parte do problema identificado na classificação dos feedbacks, das evidências das APIs e tabelas disponíveis, das metas do ano e do backlog trimestral já existente.

---

## Sumário

1. [Decisão executiva](#1-decisão-executiva)
2. [Ponto de partida](#2-ponto-de-partida)
3. [Como as restrições foram analisadas](#3-como-as-restrições-foram-analisadas)
4. [Restrições técnicas](#4-restrições-técnicas)
5. [Restrições de dados e cálculo](#5-restrições-de-dados-e-cálculo)
6. [Restrições operacionais](#6-restrições-operacionais)
7. [Restrições de produto, conduta e regulação](#7-restrições-de-produto-conduta-e-regulação)
8. [Restrições de capacidade e backlog](#8-restrições-de-capacidade-e-backlog)
9. [Incertezas que precisam ser resolvidas](#9-incertezas-que-precisam-ser-resolvidas)
10. [Critérios de decisão](#10-critérios-de-decisão)
11. [Soluções candidatas](#11-soluções-candidatas)
12. [Comparação das alternativas](#12-comparação-das-alternativas)
13. [Solução priorizada](#13-solução-priorizada)
14. [Escopo e não escopo](#14-escopo-e-não-escopo)
15. [Modelo conceitual da solução](#15-modelo-conceitual-da-solução)
16. [Estados da operação](#16-estados-da-operação)
17. [Contrato de dados necessário](#17-contrato-de-dados-necessário)
18. [Erros, elegibilidade e próximos passos](#18-erros-elegibilidade-e-próximos-passos)
19. [Performance, data freshness e cache](#19-performance-data-freshness-e-cache)
20. [Implantação em fatias](#20-implantação-em-fatias)
21. [Riscos da solução escolhida](#21-riscos-da-solução-escolhida)
22. [Validação inicial da decisão](#22-validação-inicial-da-decisão)
23. [Relação com metas e guardrails](#23-relação-com-metas-e-guardrails)
24. [O que fica no backlog](#24-o-que-fica-no-backlog)
25. [Conclusão](#25-conclusão)

---

## 1. Decisão executiva

### Solução priorizada

> **Posição confiável e acompanhável de renda fixa**: uma capacidade de back-end, consumida pelos canais digitais, que representa cada investimento de forma completa, atualizada, datada e compreensível desde a solicitação da aplicação até o resgate, com estado da operação, valor bruto e líquido, impostos, vencimento, carência, elegibilidade, histórico e erros explicáveis.

A tese é **uma capacidade, não uma feature**: uma única capacidade de representação do investimento — estado, posição e erro com a mesma verdade operacional — consumida por todos os canais, em vez de funcionalidades isoladas por tela. O **escopo mínimo** dessa capacidade, que não pode ser cortado sem descaracterizar a solução, é:

1. **estado acompanhável** da operação (solicitada, aceita pendente de liquidação, liquidada, posição atualizada, rejeitada, falhou, cancelada), com previsão e linha do tempo;
2. **posição completa com data-base** — bruto, líquido, impostos, vencimento, carência e elegibilidade, com o data freshness conhecido;
3. **erro semântico com pré-validação mínima** — motivo estável, próximo passo e checagem prévia das regras que hoje viram `ERRO_GENERICO`.

Todo o restante — histórico consolidado completo, D0/cache amplo, informação de produto e comparador, rentabilidade percentual e comparação com CDI, alertas e base para simulador — é **incremento condicionado**: entra em fatias posteriores, se o núcleo validar e se houver capacidade, sem competir com ele no trimestre. Se só couber parte da solução, corta-se incremento, nunca núcleo.

Em linguagem simples, a solução responde continuamente a seis perguntas do cooperado:

1. **Meu dinheiro foi investido?**
2. **Onde ele está e qual é o estado da operação?**
3. **Quanto eu tenho bruto e quanto tenho líquido?**
4. **Quando vence e quando posso resgatar?**
5. **O que aconteceu com meu investimento ao longo do tempo?**
6. **Se algo não puder ser feito, por quê e qual é o próximo passo?**

### Por que esta solução

A classificação dos 26 feedbacks de cooperados mostrou um grupo de causas de **13 de 26** em três mecanismos distintos:

- informação de produto insuficiente (`INFO_PRODUTO`, 5);
- dado existente ou derivável, mas não exposto de forma útil (`EXPOSICAO_DADO`, 4);
- data freshness — há quanto tempo o dado foi atualizado — e estado da operação insuficientes (`DATA_FRESHNESS_ESTADO`, 4).

Nenhum mecanismo domina isolado, e recodificando os itens contestáveis do agrupamento (C09, C01 e C04) ele cai para 10 de 26. A decisão abaixo não se apoia nessa maioria aritmética, e sim na corroboração técnica a seguir: APIs, tabelas, carga D1 e erro genérico apontam para o mesmo mecanismo.

A etapa mais recorrente da jornada é **acompanhar** o investimento, com 9 de 26 feedbacks. Acompanhar e resgatar somam 14 de 26. Isso indica que a experiência não quebra apenas na venda ou na aplicação: ela quebra principalmente depois que o cooperado já confiou o dinheiro ao sistema.

As APIs e tabelas reforçam esse diagnóstico:

- a tabela `POSICAO` contém vencimento completo, fim de carência, juros, IR, IOF e valor líquido;
- as APIs documentadas expõem principalmente valor bruto e poucos atributos;
- a aplicação e o resgate retornam erro genérico;
- a liquidação ocorre até as 17 horas;
- a carga de saldo é D1;
- há baixa performance em endpoints de renda fixa;
- uma cooperativa relatou reclamação no Banco Central porque o cooperado não visualizou o investimento no dia da aplicação.

Portanto, o problema não é somente “o aplicativo é lento”, “falta simulador” ou “falta produto novo”. O problema central é que o canal digital não entrega uma **representação confiável do investimento**.

### O que a solução não é

A solução priorizada não é:

- apenas antecipar a carga de D1 para D0;
- apenas colocar cache nas APIs de consulta;
- apenas redesenhar telas;
- apenas criar um simulador;
- apenas reduzir o valor mínimo;
- apenas ampliar a prateleira com Tesouro Direto, LF ou novos fundos;
- uma promessa de liquidez ou resgate fora das regras do produto.

Essas alternativas podem ter valor, mas, isoladas, não corrigem o mecanismo principal identificado.

### Princípio da decisão

> **Antes de pedir mais dinheiro ao cooperado, o sistema precisa provar, de forma contínua e compreensível, onde está o dinheiro que ele já investiu.**

Esse princípio conecta guardrails, experiência e negócio:

- reduz sensação de dinheiro desaparecido ou preso;
- diminui reclamações e contatos de suporte;
- aumenta confiança para usar o canal digital;
- melhora a chance de reaplicação e captação líquida sustentável;
- cria base de dados e estado para simulador, alertas, comparação e futuras recomendações responsáveis.

---

## 2. Ponto de partida

### 2.1 Contexto

O sistema cooperativo fictício está modernizando internet banking e mobile. O Product Owner de investimentos é responsável por garantir que serviços, APIs e infraestrutura de back-end sustentem a jornada do cooperado e as necessidades das cooperativas.

O escopo de produto é renda fixa, especificamente:

- RDC;
- LCI;
- LCA.

### 2.2 Metas do ano

- atingir NPS 90 na experiência digital;
- aumentar a captação de renda fixa em 10%;
- ampliar o uso de canais digitais em 25%.

### 2.3 Hierarquia de decisão

A priorização segue a hierarquia definida na metodologia:

1. **Guardrails (proteções do cooperado):** confiança, conduta, acesso ao próprio dinheiro, transparência, reclamação regulatória e auditoria;
2. **Sucesso da jornada:** conseguir entender, aplicar, acompanhar, resgatar e conferir;
3. **NPS:** resultado percebido da experiência;
4. **Resultados de negócio:** captação líquida e adoção digital.

Essa ordem evita perseguir captação de curto prazo sacrificando confiança. Em investimentos, uma contratação mal compreendida ou uma posição invisível pode gerar detrator, reclamação e resgate, anulando o ganho inicial de captação.

### 2.4 Problema raiz adotado para esta etapa

> A experiência de renda fixa falha porque o canal digital não entrega uma representação confiável, atualizada e compreensível do investimento. Informações essenciais de produto, posição, líquido, vencimento, carência, histórico e estado da operação estão ausentes, atrasadas, pouco expostas ou comunicadas de forma genérica. Como consequência, o cooperado não entende o que contratou, não confirma o que aconteceu, não sabe quanto tem e não sabe por que não consegue movimentar.

### 2.5 Dores principais

**Cooperados**

- não enxergar a aplicação após investir;
- não saber quanto tem líquido;
- não saber vencimento completo e carência;
- não entender produto, risco e custos;
- receber erro sem explicação ao aplicar ou resgatar;
- sentir o dinheiro preso;
- não conseguir conferir histórico completo;
- enfrentar lentidão em horários de pico;
- encontrar valor mínimo alto;
- ter dificuldade para comparar produtos e encontrar ações.

**Cooperativas singulares — dor evidenciada** (observação no corpus)

- reclamação no BACEN quando o cooperado não enxerga o investimento no dia da aplicação (S04), com o retrabalho e o risco dela decorrentes;
- indisponibilidade da aba de investimentos em pico (S08).

**Cooperativas singulares — demanda inferida** (inferência a partir de pedidos, não dor evidenciada)

- *[Inferência]* ter no canal rentabilidade percentual, histórico e comparação com CDI para orientar o cooperado (pedidos S02, S06 e S10);
- *[Inferência]* ampliar prateleira e equilibrar captação própria, retenção no sistema, suitability e capacidade operacional (pedidos S01, S03, S05, S07, S09 e S11).

---

## 3. Como as restrições foram analisadas

As restrições foram separadas em quatro tipos de afirmação:

| Tipo | Significado |
|---|---|
| **Fato do case** | Informação explicitamente presente no enunciado, APIs, tabelas, feedbacks ou backlog |
| **Inferência** | Conclusão provável a partir dos materiais, ainda dependente de confirmação |
| **Hipótese** | Explicação possível que precisa de evidência adicional |
| **Incerteza** | Informação ausente que pode mudar escopo, esforço ou prioridade |

Essa separação é importante porque uma boa decisão de produto não deve transformar ausência de informação em certeza técnica. Ao mesmo tempo, a falta de todos os dados não pode paralisar a priorização: é preciso decidir com a evidência disponível, declarar premissas e definir o que será validado primeiro.

### Service blueprint resumido

| Camada | Situação atual | Restrição ou risco |
|---|---|---|
| Cooperado | Aplica, consulta, tenta resgatar e reclama quando não entende | Expectativa de confirmação imediata e acesso ao dinheiro |
| Canal digital | Exibe poucos dados, erro genérico e sofre lentidão | Depende de contrato de API, conteúdo e estado vindos do back-end |
| APIs | Expõem subconjunto da posição e movimentações por operação | Contrato incompleto, sem estado, sem data-base clara e sem erro semântico |
| Regras de negócio | Liquidação até as 17h, cancelamento em janela, carência e valor mínimo | Regras legítimas podem parecer bloqueio quando não são comunicadas |
| Dados | `POSICAO` e `MOVIMENTO` contêm campos relevantes | Carga D1, qualidade, cálculo e conciliação precisam ser validados |
| Operação da cooperativa | Atende dúvidas, reclamações e exceções | Retrabalho e risco de reclamação regulatória |
| Governança | Metas comerciais, auditoria externa e conduta | Captação não pode atropelar transparência, suitability e conformidade |

O blueprint mostra que a dor aparece na tela, mas nasce na combinação de dado, regra, estado, contrato de API e operação. Por isso, uma solução apenas visual seria insuficiente.

#### Diagrama 1 — Service blueprint da experiência atual

```mermaid
flowchart TB
    subgraph COOPERADO["Cooperado"]
        C1["Entender produto"]
        C2["Aplicar"]
        C3["Acompanhar posição"]
        C4["Resgatar"]
        C5["Conferir histórico"]
    end

    subgraph CANAL["Canal digital"]
        F1["Pouca informação de produto"]
        F2["Erro genérico"]
        F3["Bruto sem líquido e sem data-base clara"]
        F4["Bloqueio sem motivo"]
        F5["Histórico incompleto"]
    end

    subgraph BACKEND["APIs e regras"]
        B1["Títulos com poucos atributos"]
        B2["Sem estado acompanhável"]
        B3["Posição parcial"]
        B4["Carência e elegibilidade invisíveis"]
        B5["Movimentações só por operação"]
    end

    subgraph DADOS["Dados e operação"]
        D1["POSICAO com campos relevantes"]
        D2["Liquidação até as 17h"]
        D3["Carga D1"]
        D4["Regras por produto e cooperativa"]
        D5["MOVIMENTO com bruto, impostos e líquido"]
    end

    subgraph SUPORTE["Cooperativa e governança"]
        S1["Dúvida e retrabalho"]
        S2["Reclamação"]
        S3["Risco de conduta"]
        S4["Auditoria e conformidade"]
    end

    C1 --> F1 --> B1
    C2 --> F2 --> B2 --> D2
    C3 --> F3 --> B3 --> D1
    C3 --> D3
    C4 --> F4 --> B4 --> D4
    C5 --> F5 --> B5 --> D5
    F2 --> S1
    F3 --> S2
    F4 --> S2
    B1 --> S3
    S4 -. "guardrail" .-> BACKEND
```

A leitura visual deixa claro que o canal é onde a dor aparece, mas não é onde ela nasce sozinha. O back-end precisa fornecer estado, dado, regra e erro com semântica suficiente para a experiência ser compreensível.

#### Diagrama 2 — Mapa causal do problema

```mermaid
flowchart LR
    A["Informação de produto insuficiente"] --> G["Cooperado não entende o que contratou"]
    B["Dado existente não exposto"] --> H["Não sabe líquido, vencimento e carência"]
    C["Carga D1 e estado invisível"] --> I["Não confirma onde está o dinheiro"]
    D["Erro genérico"] --> J["Não sabe por que não consegue movimentar"]
    E["Baixa performance em pico"] --> K["Não acessa a posição quando precisa"]
    F["Valor mínimo alto"] --> L["Barreira de entrada"]

    G --> M["Perda de confiança"]
    H --> M
    I --> M
    J --> M
    K --> M
    L --> N["Menor conversão inicial"]

    M --> O["Detração e NPS pressionado"]
    M --> P["Menos uso digital bem-sucedido"]
    M --> Q["Reclamação e retrabalho"]
    M --> R["Menor reaplicação e captação líquida"]
    N --> R
```

O mapa causal mostra por que a solução priorizada não pode ser apenas performance, apenas simulador ou apenas prateleira: vários mecanismos convergem para perda de confiança, e é essa confiança que sustenta NPS, canal digital e captação sustentável.

---

## 4. Restrições técnicas

### 4.1 APIs atuais expõem apenas parte da posição

**Fato do case:** o endpoint de posição retorna operação, nome, valor aplicado, valor bruto e quantidade. O endpoint de detalhes retorna valor bruto, ano de vencimento no exemplo, taxa bruta anual, indexador e percentual do indexador.

**Restrição:** o canal não recebe, pela documentação disponível, campos essenciais como:

- valor líquido;
- juros acumulados;
- IR e IOF;
- data completa de vencimento;
- data de fim de carência;
- data e hora da aplicação;
- rentabilidade percentual;
- data-base da posição;
- estado da operação;
- elegibilidade para resgate;
- motivo de eventual bloqueio.

**Implicação:** mesmo que a interface seja redesenhada, ela continuará sem matéria-prima para responder às perguntas do cooperado.

### 4.2 Não há estado acompanhável da operação

**Fato do case:** aplicação e resgate retornam mensagem de sucesso informando liquidação até as 17 horas. O cancelamento pode ser solicitado entre 00:00 e 17:59.

**Inferência:** não há, na documentação, um modelo explícito de estados intermediários entre solicitação, validação, liquidação, atualização da posição, conclusão, rejeição ou falha.

**Restrição:** entre a ação do cooperado e a visibilidade na posição existe um intervalo opaco. Nesse intervalo, o cooperado não sabe se a operação foi recebida, está pendente, foi liquidada, falhou ou apenas ainda não foi carregada.

**Premissa sobre as janelas:** liquidação até as 17h e cancelamento até as 17:59 só se reconciliam se o cancelamento valer enquanto a operação não liquidou, com corrida resolvida pelo estado; a semântica completa, com exemplo, está na seção 6.1.

**Implicação:** D0 ajuda, mas não elimina a necessidade de estado. Mesmo com atualização no mesmo dia, continuam existindo janelas de liquidação, fins de semana, feriados, rejeições e falhas.

### 4.3 Erro genérico impede diagnóstico e recuperação

**Fato do case:** aplicação e resgate retornam `ERRO_GENERICO` e “Operação não concluída”.

**Restrição:** o cooperado e o canal não sabem distinguir, por exemplo:

- saldo insuficiente;
- valor abaixo do mínimo;
- produto em carência;
- fora da janela operacional;
- limite excedido;
- produto indisponível;
- falha temporária;
- erro de validação;
- necessidade de atendimento assistido.

**Implicação:** erro sem semântica transforma regra legítima, problema corrigível e falha técnica na mesma experiência: bloqueio sem próximo passo.

### 4.4 Baixa performance em endpoints de renda fixa

**Fato do case:** o enunciado reconhece baixa performance em alguns endpoints. Cooperado relata lentidão de manhã e no fim da tarde. Cooperativa relata aba de investimentos indisponível em horários de pico.

**Incerteza:** não há dados de latência, throughput, erro, saturação, consultas ao banco, dependências externas ou distribuição de carga.

**Restrição:** não é possível afirmar que cache, índice, escala horizontal ou reescrita de endpoint seja a correção principal sem diagnóstico.

**Implicação:** performance precisa ser tratada com observabilidade e teste de carga. Cache pode ser parte da solução de leitura, mas não deve mascarar gargalo de escrita, consulta ineficiente ou dependência instável.

### 4.5 Carga de saldo em D1

**Fato do case:** o backlog prevê evoluir a carga para atualização em D0 em vez de D1.

**Restrição:** a posição consultada pode não refletir aplicações e resgates recentes.

**Implicação:** o canal precisa distinguir:

- operação solicitada;
- operação aceita;
- operação liquidada;
- posição atualizada;
- posição ainda pendente de atualização.

Sem essa distinção, ausência temporária de dado é interpretada como desaparecimento do dinheiro.

### 4.6 Histórico consolidado não está disponível como capacidade completa

**Fato do case:** existe endpoint de movimentações por operação, retornando data, descrição e valor. O backlog prevê API de histórico de movimentações do cliente em renda fixa.

**Inferência:** falta histórico consolidado por cooperado/conta, com filtros, status, impostos, líquido, paginação e conciliação entre movimentações e posição.

**Restrição:** consultar operação por operação não resolve a necessidade de reconstruir a trajetória completa do investimento.

### 4.7 Contrato de API precisa evoluir sem quebrar canais

**Inferência:** internet banking, mobile e possivelmente canais das cooperativas consomem os serviços atuais.

**Restrições:**

- versionamento e compatibilidade;
- campos opcionais e evolução gradual;
- autenticação e autorização por cooperado, conta e cooperativa;
- prevenção de acesso indevido a operação de outro cooperado;
- paginação e filtros para históricos longos;
- idempotência para aplicação, resgate e cancelamento;
- correlação entre solicitação, operação, movimentação e suporte;
- limites de taxa e proteção contra abuso;
- observabilidade por endpoint, cooperativa, produto e horário.

**Implicação:** não basta adicionar campos em uma resposta. É preciso desenhar contrato, segurança, evolução e operação do serviço.

### 4.8 Cache pode melhorar velocidade e piorar confiança

**Fato do case:** o backlog prevê cache para APIs de consulta.

**Restrição:** se o dado de origem já está atrasado ou se a invalidação for mal desenhada, o cache entregará informação desatualizada mais rapidamente.

**Implicação:** toda resposta em cache precisa carregar data-base, idade do dado e regra de invalidação após aplicação, resgate, cancelamento e carga de posição. Para estado da operação, a exigência de data freshness é mais rigorosa do que para conteúdo estático de produto; a métrica é a idade/defasagem do dado servido (data age/lag).

### 4.9 Dependência dos canais digitais

**Fato do case:** o foco do Product Owner é back-end, serviços e APIs.

**Restrição:** API completa não gera valor se aplicativo e internet banking não exibirem estado, líquido, datas, elegibilidade e mensagens de erro de forma compreensível.

**Implicação:** a solução é liderada pelo back-end, mas exige contrato de experiência com os canais: quais campos serão exibidos, em que momento, com qual linguagem e com qual comportamento em erro, atraso e indisponibilidade.

---

## 5. Restrições de dados e cálculo

### 5.1 Parte relevante do dado já existe

**Fato do case:** a tabela `POSICAO` contém, entre outros campos:

- data da posição;
- produto;
- indexador e percentual do indexador;
- taxa anual;
- data e hora da aplicação;
- data de vencimento;
- data de fim de carência;
- quantidade original e atual;
- PU de emissão e atual;
- valor bruto de emissão e atual;
- juros;
- IOF;
- IR;
- valor líquido.

A tabela `MOVIMENTO` contém data e hora, tipo, descrição, quantidade, PU e valores bruto, IOF, IR e líquido.

**Implicação:** há uma oportunidade relevante de expor e organizar dado existente antes de criar novas fontes. Isso tende a reduzir risco e tempo de valor em comparação com lançar novo produto ou reconstruir toda a jornada.

### 5.2 Existir na tabela não significa estar pronto para o canal

**Incertezas:**

- qualidade e completude dos campos;
- frequência real de atualização;
- regras de cálculo de PU, juros, IR, IOF e líquido;
- tratamento de resgate parcial;
- agregação de múltiplas aplicações do mesmo produto;
- diferença entre valor líquido atual, valor líquido de resgate e estimativa;
- data-base e horário de corte;
- conciliação entre `POSICAO`, `MOVIMENTO`, conta corrente e liquidação;
- comportamento em fim de semana, feriado e falha de carga.

**Restrição:** expor número errado com aparência de precisão é pior do que não expor. Valor líquido, rentabilidade e comparação com CDI exigem definição, teste e reconciliação.

### 5.3 Bruto, líquido e rentabilidade precisam de semântica

O cooperado não precisa apenas de mais números. Ele precisa saber o que cada número significa.

Definições mínimas:

- **Valor aplicado:** principal investido, considerando aportes e resgates parciais conforme regra definida;
- **Valor bruto atual:** posição antes de impostos e custos aplicáveis;
- **Juros acumulados:** rendimento bruto acumulado;
- **IR e IOF:** valores estimados ou efetivamente incidentes, com data-base;
- **Valor líquido atual:** estimativa do que seria recebido em resgate na data-base, se elegível;
- **Rentabilidade percentual:** retorno no período, bruto e/ou líquido, com método de cálculo explícito;
- **Comparação com CDI:** rentabilidade do investimento e CDI no mesmo período, sem misturar períodos ou bases diferentes.
- **Regra tributária do lote:** a tributação vale pela data de emissão/integralização do lote, não só pelo tipo de produto. Uma mudança de lei com estoque preservado (como a Lei nº 15.588/2026, sancionada em 15/12/2026 e aguardando regulamentação) faz lotes do mesmo produto conviverem com regras diferentes na mesma posição. O cálculo de líquido precisa carregar a regra por lote (`P17`) e nunca recalcular lote antigo com regra nova.

**Restrição:** rentabilidade percentual e comparação com CDI podem induzir decisão errada se ignorarem impostos, aportes, resgates parciais, carência e período.

### 5.4 Cada aplicação pode ser um lote com regras próprias

**Inferência:** aplicações em datas diferentes podem ter vencimento, carência, taxa, imposto e elegibilidade diferentes, mesmo quando o nome do produto é igual.

**Restrição:** agregar tudo em um único saldo sem permitir detalhar por operação pode esconder por que parte do dinheiro pode ser resgatada e outra parte não.

**Implicação:** a experiência precisa combinar visão consolidada e detalhe por operação/lote.

### 5.5 Estado provisório não pode virar saldo duplicado

**Restrição:** ao mostrar aplicação pendente antes da carga da posição, o sistema precisa evitar:

- somar operação pendente e posição já atualizada duas vezes;
- tratar solicitação como liquidação concluída;
- permitir resgate de valor ainda não elegível;
- esconder rejeição posterior;
- divergir do extrato da conta corrente.

**Implicação:** estado provisório exige conciliação, chaves de correlação e transição clara para posição final.

---

## 6. Restrições operacionais

### 6.1 Janelas de liquidação e cancelamento

**Fatos do case:**

- aplicação e resgate informam liquidação até as 17 horas;
- cancelamento é permitido entre 00:00 e 17:59.

Os materiais não explicam como as duas janelas se relacionam. Adota-se, como **premissa declarada a validar** com operação e core, a semântica a seguir:

- **“Liquidação até as 17h” é janela de processamento**, não instante garantido: a operação aceita liquida em algum momento até as 17h do dia da janela aplicável (ou na próxima janela, fora dela);
- **cancelamento até as 17:59 só vale se a operação ainda não tiver liquidado**. A janela de cancelamento mais longa não reabre operação já liquidada;
- a corrida entre liquidar e cancelar é resolvida por **transição de estado atômica**: vence o evento registrado primeiro no estado da operação. Cancelamento registrado antes da liquidação bloqueia a liquidação; liquidação registrada antes torna o cancelamento recusável, com motivo semântico;
- o estado exposto ao canal deve dizer se ainda pode cancelar (`podeCancelar`) e até quando, em vez de deixar o cooperado inferir pelo relógio.

Exemplo: aplicou às 16h50 e pediu cancelamento às 17h30. Se a operação ainda estava pendente de liquidação, o cancelamento é registrado e o valor não é investido. Se já tinha liquidado (por exemplo, às 17h05), o cancelamento é recusado com o motivo “operação já liquidada”, o dinheiro está investido — ainda que a posição só apareça na carga D1 — e a saída passa a ser o resgate, conforme carência e liquidez do produto. Em nenhum dos dois casos o dinheiro fica sem estado: ou cancelado, ou liquidado pendente de posição.

**Inferência a validar:** os materiais não dizem se o cancelamento vale para aplicação, resgate ou ambos, nem se só no mesmo dia da solicitação. Esta proposta assume, até validação, que vale para ambos dentro do mesmo ciclo de liquidação; se o alcance real for menor, o estado e o `podeCancelar` precisam refletir o alcance confirmado, e a comunicação não pode prometer cancelamento onde ele não existe.

**Restrições:**

- solicitações fora da janela precisam de previsão clara;
- fins de semana e feriados alteram expectativa;
- cancelamento solicitado não é necessariamente cancelamento concluído;
- resgate aceito não significa dinheiro já disponível na conta;
- aplicação aceita não significa posição final atualizada.

**Implicação:** a comunicação precisa separar solicitação, aceitação, liquidação e disponibilidade — e, na janela das 17:00 às 17:59, dizer explicitamente em qual desses estados a operação está.

### 6.2 Carência e liquidez são regras do produto, não defeitos

RDC, LCI e LCA podem ter regras diferentes de carência, vencimento e liquidez. Nem todo pedido de resgate pode ou deve ser atendido imediatamente.

**Restrição:** a solução não deve prometer liberar dinheiro fora da regra. Ela deve tornar a regra visível antes da contratação e durante a permanência:

- quando termina a carência;
- se há liquidez após a carência;
- qual é o vencimento;
- qual é o impacto tributário de resgatar em cada momento;
- qual alternativa segura existe quando o resgate não é elegível.

### 6.3 Atendimento e reclamações

**Fato do case:** houve reclamação no Banco Central por invisibilidade do investimento no dia da aplicação.

**Restrição:** quando o canal não explica estado e prazo, a cooperativa absorve contato, retrabalho e risco regulatório.

**Implicação:** suporte precisa enxergar o mesmo estado que o cooperado, com linha do tempo, motivo e próximo passo. Caso contrário, cada atendimento vira investigação manual.

### 6.4 Heterogeneidade das cooperativas

**Inferência:** cooperativas singulares podem ter produtos, taxas, valores mínimos, limites, horários, campanhas e capacidade de atendimento diferentes.

**Restrição:** uma solução central precisa parametrizar regras por cooperativa sem transformar cada exceção em código específico.

**Implicação:** produto, elegibilidade, comunicação e rollout devem considerar variação entre singulares.

### 6.5 Implantação e suporte à mudança

**Restrições:**

- canais precisam evoluir junto com APIs;
- cooperativas precisam de comunicação e treinamento;
- suporte precisa de roteiros para estados pendentes, rejeições e divergências;
- implantação deve ser gradual, com monitoramento e possibilidade de reversão;
- dados históricos podem exigir backfill ou tratamento de operações antigas sem estado completo.

---

## 7. Restrições de produto, conduta e regulação

### 7.1 Transparência de risco, custo e garantia

Os feedbacks mostram falta de informação sobre risco, custos e explicações claras, além de percepção de taxas escondidas.

**Restrição:** a solução precisa apresentar, em linguagem simples:

- quem é o emissor/devedor;
- qual é a garantia aplicável e seus limites;
- carência, vencimento e liquidez;
- tributação e custos;
- diferença entre rendimento bruto e líquido;
- riscos relevantes do produto.

Não basta disponibilizar documento longo se a informação decisória não aparece no momento da escolha e do acompanhamento.

### 7.2 Suitability e recomendação

A sugestão de recomendações de produtos pode ajudar a escolha, mas também pode gerar venda inadequada se ignorar objetivo, prazo, liquidez, conhecimento, situação financeira e tolerância a risco.

**Restrição:** recomendação personalizada exige governança de suitability, registro da base da recomendação e monitoramento de conduta.

**Implicação:** recomendação não deve ser a primeira solução enquanto o cooperado ainda não consegue entender e acompanhar os produtos atuais.

### 7.3 Simulador pode criar expectativa errada

Simulação de aplicação ou resgate antecipado é útil, mas depende de premissas:

- taxa futura;
- indexador;
- imposto;
- carência;
- data de resgate;
- custos;
- valor líquido estimado.

**Restrição:** simulador sem base de dados confiável pode produzir número bonito e errado, aumentando frustração e risco de conduta.

**Implicação:** a base de posição, cálculo e estado deve vir antes ou junto com uma simulação responsável.

### 7.4 Novos produtos ampliam risco e complexidade

Tesouro Direto, LF e novos fundos não são apenas “mais itens na prateleira”. Eles envolvem modelos diferentes de:

- emissor e risco;
- garantia;
- liquidez;
- tributação;
- custódia;
- suitability;
- distribuição;
- operação e suporte;
- efeito sobre funding da cooperativa.

**Restrição:** ampliar prateleira antes de corrigir a jornada atual pode escalar a mesma opacidade para produtos mais complexos.

### 7.5 Auditoria externa é guardrail

**Fato do case:** o backlog inclui controle de margem de renda variável para resolução de ponto de auditoria externa.

**Incerteza:** prazo, consequência, esforço e dependências desse item não foram informados.

**Restrição:** ele não deve ser descartado apenas porque não ataca diretamente a dor de renda fixa. Auditoria pode ter prazo e consequência institucional relevantes.

**Implicação:** a ordenação final do backlog precisa tratar esse item como compromisso de conformidade até que prazo e risco sejam esclarecidos.

### 7.6 Privacidade, segurança e acessibilidade

Dados de investimento são sensíveis. A solução precisa considerar:

- autenticação e autorização;
- registro de acesso e trilha de auditoria;
- minimização de dados expostos;
- proteção contra enumeração de operações;
- linguagem acessível e compreensível;
- funcionamento em canais com diferentes capacidades.

---

## 8. Restrições de capacidade e backlog

### 8.1 O trimestre já está cheio

**Fato do case:** as demandas já planejadas consumiriam todo o trimestre:

1. evolução da API de aplicação e resgate para performance;
2. API de histórico de movimentações;
3. carga de saldo em D0;
4. controle de margem de renda variável para auditoria externa;
5. API de simulador de investimento;
6. cache para APIs de consulta.

**Restrição:** não existe capacidade livre para simplesmente adicionar uma nova solução grande sem trade-off.

### 8.2 O backlog atual ataca partes do problema, mas de forma fragmentada

| Item do backlog | Contribuição | Limite |
|---|---|---|
| API de aplicação/resgate para performance | Pode reduzir lentidão e falha | Não garante erro explicável nem elegibilidade visível |
| API de histórico | Ajuda conferência e confiança | Precisa de status, impostos, líquido e conciliação |
| Carga D0 | Reduz atraso de visibilidade | Não elimina estados intermediários nem falta de líquido/carência |
| Auditoria de renda variável | Protege conformidade | Não ataca dor de renda fixa |
| Simulador | Ajuda decisão e comparação | Depende de cálculo e premissas confiáveis |
| Cache de consulta | Pode melhorar performance | Pode acelerar dado desatualizado |

**Leitura:** executar o backlog como itens isolados pode melhorar componentes sem entregar a experiência completa de confiança.

### 8.3 A solução priorizada deve reorganizar o backlog, não apenas somar escopo

A oportunidade está em conectar itens já planejados em torno de um resultado:

- D0 e cache servem ao data freshness e à performance da posição;
- histórico serve à conferência;
- evolução de aplicação/resgate serve a estado, elegibilidade e erro semântico;
- simulador pode ser adiado ou reduzido até a base de cálculo estar confiável;
- auditoria precisa ser protegida conforme prazo e risco.

O trade-off detalhado será tratado na etapa de ordenação do backlog, mas a decisão de solução já precisa nascer viável dentro dessa restrição.

---

## 9. Incertezas que precisam ser resolvidas

As perguntas abaixo não impedem a escolha da direção, mas precisam ser respondidas antes de fechar escopo, estimativa e compromisso de entrega.

### Produto e negócio

- Qual é o NPS atual de renda fixa e de renda variável?
- Qual é a captação bruta e líquida atual por produto, canal e cooperativa?
- Qual é o uso atual de canais digitais e como ele é medido?
- Qual é a distribuição de tickets e demanda por valores abaixo de R$ 1.000?
- Quais produtos e regras variam por cooperativa?
- Qual é o efeito esperado de Tesouro Direto, LF e fundos sobre funding da singular?

### Jornada e operação

- Quais são os motivos reais de erro em aplicação e resgate?
- Quantos cooperados abandonam cada etapa?
- Quantos contatos e reclamações são gerados por invisibilidade, erro e carência?
- Qual é o tempo real entre solicitação, liquidação, carga e visibilidade?
- Como suporte e cooperativas enxergam a operação hoje?

### Tecnologia e dados

- Qual é a causa da baixa performance em pico?
- Quais endpoints têm pior latência e erro?
- A carga D1 é limitação de batch, core, conciliação ou janela operacional?
- Os campos de `POSICAO` e `MOVIMENTO` estão completos e reconciliados?
- Quem é dono do cálculo de PU, juros, IR, IOF e líquido?
- Existe identificador único e correlação entre solicitação, operação e movimentação?
- Qual é a capacidade dos canais para consumir novo contrato?

### Governança

- Qual é o prazo e a consequência do ponto de auditoria externa?
- Quais textos de risco, custo e garantia precisam de aprovação de compliance?
- Quais regras de suitability se aplicam a comparação, simulador e recomendação?
- Quais métricas de guardrail serão monitoradas durante rollout?

### Premissas adotadas até a validação

1. Os campos existentes em `POSICAO` e `MOVIMENTO` são uma base aproveitável, mas precisam de validação de qualidade e cálculo.
2. É possível representar estado provisório sem alterar a regra de liquidação ou carência.
3. Os canais conseguem evoluir para exibir os novos campos e estados em fatias.
4. O item de auditoria tem relevância institucional e não será removido sem evidência de prazo e risco.
5. A solução pode ser implantada gradualmente por cooperativa, produto ou percentual de cooperados.

---

## 10. Critérios de decisão

### 10.1 Portões eliminatórios

Antes de comparar benefícios, cada alternativa precisa passar por quatro filtros:

1. **Guardrail:** não piora confiança, conduta, acesso ao dinheiro, transparência ou auditoria;
2. **Problema raiz:** ataca mecanismo relevante identificado na classificação, não apenas sintoma visível;
3. **Viabilidade:** pode ser fatiada dentro das restrições do trimestre e das dependências conhecidas;
4. **Mensurabilidade:** permite observar se a dor diminuiu e se houve efeito colateral.

Uma alternativa que falha em guardrail não é compensada por promessa de captação.

### 10.2 Critérios comparativos

| Critério | Pergunta de decisão |
|---|---|
| Cobertura do problema raiz | Quantos mecanismos centrais a alternativa ataca de forma direta? |
| Severidade da dor | Ela reduz bloqueios, invisibilidade e quebra de confiança? |
| Sucesso da jornada | Ela ajuda o cooperado a concluir entender, aplicar, acompanhar, resgatar e conferir? |
| NPS | Ela reduz causas estruturais de detração? |
| Captação líquida | Ela aumenta aplicação e reaplicação sem estimular contratação mal compreendida ou resgate posterior? |
| Canal digital | Ela aumenta uso digital bem-sucedido, não apenas tentativas? |
| Cooperativas | Ela reduz retrabalho, reclamação e necessidade de atendimento assistido? |
| Tempo de valor | Ela entrega benefício em fatias antes do fim do trimestre? |
| Esforço e dependência | Quantas áreas, sistemas e regras precisam mudar? |
| Risco | Qual é o risco técnico, operacional, regulatório e de conduta? |
| Reversibilidade | É possível implantar gradualmente e reverter se houver dano? |
| Aprendizado | Ela gera evidência para próximas decisões de backlog? |

### 10.3 Como a comparação será feita

A comparação usa leitura qualitativa — alta, média ou baixa — acompanhada de justificativa. Não será criado um escore composto com pesos arbitrários, porque isso produziria precisão enganosa diante das incertezas atuais.

A decisão segue ordem de prioridade:

1. proteger guardrails;
2. atacar o problema raiz;
3. melhorar sucesso da jornada;
4. contribuir para NPS, captação e canal digital;
5. considerar esforço, risco e tempo de valor.

Isso significa que uma alternativa barata, mas periférica, não vence uma alternativa mais estrutural apenas por ser mais fácil. Ao mesmo tempo, a alternativa estrutural precisa ser fatiável para não virar um programa inviável.

---

## 11. Soluções candidatas

São **oito alternativas** (1 a 8), mais o **plano atual como referência** (alternativa 0, executar o backlog atual como itens isolados), que serve de comparação e não é uma solução candidata nova.

### Alternativa 0 — Executar o backlog atual como itens isolados

**Descrição:** manter performance de aplicação/resgate, histórico, D0, auditoria, simulador e cache como entregas separadas, sem uma capacidade unificadora de posição e estado.

**Potencial:**

- aproveita planejamento existente;
- ataca performance, histórico e data freshness;
- cria simulador para decisão.

**Limites:**

- pode entregar componentes sem experiência completa;
- não garante líquido, carência, vencimento completo e estado;
- não garante erro semântico;
- cache e D0 podem não resolver confiança se a comunicação continuar opaca;
- simulador pode nascer sobre base de cálculo ainda não confiável.

**Leitura:** é o plano atual, usado como referência. O backlog contém peças úteis, mas precisa ser reorganizado em torno de um resultado.

### Alternativa 1 — Posição confiável e acompanhável

**Descrição:** criar capacidade de back-end e contrato para canais que represente cada investimento com estado, data freshness, bruto, líquido, impostos, vencimento, carência, elegibilidade, histórico, informação de produto e erro explicável.

**Potencial:**

- ataca diretamente informação, exposição de dado e data freshness e estado;
- reduz invisibilidade e sensação de dinheiro preso;
- ajuda acompanhar, resgatar e conferir;
- cria base para simulador, alertas e comparação;
- reutiliza dados existentes e itens do backlog;
- reduz reclamação e retrabalho das cooperativas.

**Limites e riscos:**

- escopo pode crescer se não houver fatiamento rigoroso;
- exige validação de cálculo e conciliação;
- depende de evolução dos canais;
- estado provisório mal desenhado pode confundir;
- não reduz valor mínimo nem amplia prateleira.

**Leitura:** é a alternativa mais alinhada ao problema raiz e aos guardrails.

### Alternativa 2 — Antecipar carga para D0

**Descrição:** evoluir a carga de saldo para que a posição seja atualizada no mesmo dia.

**Potencial:**

- reduz invisibilidade após aplicação;
- ataca reclamação por não visualizar investimento no dia;
- melhora o data freshness percebido.

**Limites:**

- não mostra líquido, carência, vencimento completo ou histórico;
- não explica erro;
- não resolve janela de liquidação, fim de semana e rejeição;
- pode ser tecnicamente difícil se depender de batch/core;
- posição D0 ainda pode estar errada ou incompleta.

**Leitura:** componente importante, mas insuficiente como solução única.

### Alternativa 3 — Performance, cache e evolução de aplicação/resgate

**Descrição:** otimizar endpoints, implementar cache de consulta e melhorar performance de aplicação e resgate.

**Potencial:**

- ataca lentidão e indisponibilidade em pico;
- melhora sucesso de consulta e movimentação;
- pode aumentar uso digital.

**Limites:**

- não garante informação completa;
- cache pode acelerar dado desatualizado;
- erro pode continuar genérico;
- cooperado pode acessar mais rápido uma posição que continua incompreensível.

**Leitura:** necessário como fundação, mas não é a solução completa do problema raiz.

### Alternativa 4 — Conteúdo, comparador e simulador

**Descrição:** explicar produtos, padronizar comparação entre RDC, LCI e LCA e oferecer simulação de aplicação e resgate antecipado.

**Potencial:**

- ataca falta de informação antes da decisão;
- ajuda comparar prazo, liquidez, imposto e líquido;
- pode aumentar conversão e captação;
- responde a pedidos de simulação e comparação com CDI.

**Limites:**

- não resolve invisibilidade pós-aplicação;
- não resolve erro e bloqueio de resgate;
- depende de cálculo confiável;
- pode gerar expectativa errada se premissas forem fracas;
- recomendação ou simulação mal governada cria risco de conduta.

**Leitura:** forte para a etapa de decisão, mas chega cedo demais se a base de posição e cálculo não for confiável.

### Alternativa 5 — Reduzir valor mínimo e fracionar investimento

**Descrição:** permitir aplicações abaixo de R$ 1.000 ou criar degraus menores de investimento.

**Potencial:**

- remove barreira econômica direta;
- pode ampliar base de investidores e captação;
- favorece inclusão digital de cooperados com valores menores.

**Limites:**

- não corrige invisibilidade, erro, líquido e carência;
- pode aumentar custo operacional e pulverização;
- exige decisão de funding, segmentação e rentabilidade por cooperativa;
- novos investidores entrarão na mesma jornada opaca.

**Leitura:** pode ser importante para captação, mas não deve preceder confiança na jornada.

### Alternativa 6 — Ampliar prateleira e recomendação

**Descrição:** disponibilizar Tesouro Direto, LF, novos fundos e recomendações de produtos.

**Potencial:**

- amplia alternativas e pode reter recursos no sistema;
- atende pedidos das cooperativas;
- pode atrair perfis específicos.

**Limites:**

- não corrige RDC, LCI e LCA atuais;
- aumenta complexidade operacional e regulatória;
- exige suitability e educação;
- pode desviar funding da singular;
- consome capacidade do trimestre;
- escala opacidade para produtos mais complexos.

**Leitura:** **reprovada nos filtros eliminatórios** de guardrail e de problema raiz (seção 12): amplia complexidade e risco de conduta antes de corrigir o básico, e promessa de captação não compensa falha de guardrail. Não é a primeira solução para uma jornada atual que ainda não representa bem os produtos existentes.

### Alternativa 7 — Conveniência: alertas, agendamento e resgate automático

**Descrição:** avisar vencimento, permitir agendar movimentações e automatizar resgates conforme regra definida pelo cooperado.

**Potencial:**

- reduz esquecimento;
- aumenta conveniência digital;
- ajuda planejar vencimento e liquidez.

**Limites:**

- depende de datas e estado confiáveis;
- agendamento e resgate automático criam riscos de autorização, imposto, carência e execução indesejada;
- não resolve posição incompleta nem erro genérico.

**Leitura:** bons incrementos futuros sobre a base de posição confiável.

### Alternativa 8 — Redesenho de interface e encontrabilidade

**Descrição:** melhorar filtros, botão de resgate, comparação visual e fluxo de investimento nos canais.

**Potencial:**

- ataca dificuldade de encontrar ações;
- melhora compreensão visual;
- pode reduzir abandono.

**Limites:**

- interface não cria dado ausente;
- não resolve D1, cálculo, estado e erro de back-end;
- pode apenas apresentar de forma mais bonita a mesma informação incompleta.

**Leitura:** necessário como parte da adoção nos canais, mas insuficiente como solução liderada apenas por front-end.

---

## 12. Comparação das alternativas

Legenda: **A** = contribuição alta; **M** = média; **B** = baixa; **R** = risco relevante se mal executada.

Os filtros eliminatórios da seção 10.1 são aplicados primeiro, com passa/não-passa, a cada alternativa **como solução única do trimestre**. Alternativa reprovada não é descartada para sempre: ela pode voltar como componente ou incremento condicionado da solução escolhida, mas não pode ser a solução priorizada. A tabela comparativa é mantida para transparência, inclusive das reprovadas.

| Alternativa | Portões (§10.1) | Problema raiz | Guardrails | Jornada | NPS | Captação | Digital | Viabilidade no trimestre | Risco |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0. Backlog isolado (plano atual, referência) | Não passa — problema raiz incompleto | M | M | M | M | M | M | M | M |
| 1. Posição confiável e acompanhável | **Passa** | A | A | A | A | M/A indireta | A | M, com fatiamento | M |
| 2. D0 | Não passa sozinha — componente | M | M/A | M | M | B/M | M | M/B, depende do batch | M |
| 3. Performance e cache | Não passa sozinha — componente | M | M | M | M | B/M | A | M | M/R se cache ficar desatualizado |
| 4. Conteúdo, comparador e simulador | Não passa sozinha — incremento | M | M/R | M | M | A potencial | M | M | M/R conduta e cálculo |
| 5. Valor mínimo menor | Não passa — problema raiz | B | M | M | M | A potencial | M | M/B, decisão econômica | M |
| 6. Prateleira e recomendação | **Não passa — reprovada em guardrail** | B | B/R | B/M | M | M/A ambígua | M | B | A |
| 7. Alertas, agendamento e automático | Não passa sozinha — incremento | B/M | M/R | M | M | B | M | M | M/A execução |
| 8. Redesenho de interface | Não passa sozinha — componente | B/M | M | M | M | B/M | M | M | B/M |

### 12.1 Leitura da comparação

A alternativa 1 não vence porque promete resolver tudo. Ela vence porque:

- ataca o grupo de causas de mecanismos (13 de 26; 10 de 26 na sensibilidade), corroborado tecnicamente;
- protege guardrails antes de buscar captação;
- melhora a etapa mais recorrente da jornada, acompanhar;
- também ajuda resgatar e conferir;
- reutiliza dado existente;
- reorganiza itens já presentes no backlog;
- cria fundação para alternativas futuras;
- pode ser fatiada e validada gradualmente.

As alternativas 2 e 3 são componentes necessários, mas não suficientes. A alternativa 4 é a principal concorrente para captação, porém depende da base de cálculo e não resolve o pós-aplicação. A alternativa 5 ataca barreira real de entrada, mas traria mais cooperados para uma experiência ainda opaca. A alternativa 6 nem chega à comparação de benefícios: está reprovada no filtro de guardrail, e captação potencial não compensa essa falha.

### 12.2 Teste de sensibilidade

A decisão continuaria a mesma em três cenários:

1. **Se os itens contestáveis forem recodificados:** retirando C09, C01 e C04 do agrupamento, ele cai de 13 para 10 de 26 e a maioria some — mas a corroboração técnica (campos em `POSICAO` fora das APIs, D1, `ERRO_GENERICO`, S04) continua sustentando a mesma capacidade;
2. **Se apenas evidências técnicas fortes forem consideradas:** líquido ausente, vencimento incompleto, D1, erro genérico e histórico limitado continuam sustentando a solução;
3. **Se captação for ponderada mais fortemente:** simulador e valor mínimo ganham relevância, mas continuam dependendo de confiança e cálculo; eles se tornam próximos incrementos, não substitutos da base.

A decisão mudaria se novas evidências mostrassem, por exemplo:

- que a posição já é completa e atualizada nos canais, mas os feedbacks são antigos;
- que quase todos os erros são causados por indisponibilidade de um único endpoint;
- que a principal barreira de captação é ticket mínimo, com jornada atual saudável;
- que existe prazo regulatório ou de auditoria que consome toda a capacidade do trimestre.

Na ausência dessas evidências, a posição confiável e acompanhável é a escolha mais defensável.

---

## 13. Solução priorizada

### 13.1 Nome e definição

**Posição confiável e acompanhável de renda fixa**

Capacidade de back-end, consumida por internet banking e mobile, que entrega ao cooperado e à cooperativa uma visão completa, datada e acionável de cada investimento em RDC, LCI e LCA, desde a solicitação até o resgate. É **uma capacidade, não uma feature**: o escopo mínimo é estado acompanhável, posição completa com data-base e erro semântico com pré-validação mínima (seção 1); o restante do escopo abaixo é incremento condicionado a validação do núcleo e a capacidade.

### 13.2 Resultado esperado para o cooperado

Ao abrir a área de investimentos, o cooperado deve conseguir responder sem ajuda:

- quanto aplicou;
- quanto tem bruto;
- quanto tem líquido estimado;
- quanto rendeu;
- qual é a data-base da informação;
- quando vence;
- quando termina a carência;
- se pode resgatar agora;
- o que está pendente e qual é a previsão;
- o que aconteceu no histórico;
- por que uma ação não está disponível;
- qual é o próximo passo seguro.

### 13.3 Resultado esperado para a cooperativa

A cooperativa deve conseguir:

- enxergar o mesmo estado apresentado ao cooperado;
- explicar pendência, carência, erro e previsão sem investigação manual;
- reduzir contatos repetidos e reclamações;
- orientar com base em líquido, prazo e elegibilidade;
- identificar gargalos por produto, horário e cooperativa.

### 13.4 Resultado esperado para o sistema cooperativo

O sistema deve ganhar:

- contrato de dados consistente entre canais;
- observabilidade de erro, latência, data freshness e abandono;
- base para D0, cache seguro, histórico, simulador e alertas;
- menor risco de reclamação e conduta;
- fundação para captação digital sustentável.

### 13.5 Opportunity Solution Tree resumida

```mermaid
flowchart LR
    R["Resultado<br/>Cooperado confia, acompanha e movimenta<br/>renda fixa pelo canal digital"]

    R --> O1["Oportunidade<br/>Confirmar que a aplicação existe"]
    R --> O2["Oportunidade<br/>Entender quanto o investimento vale"]
    R --> O3["Oportunidade<br/>Saber quando pode usar o dinheiro"]
    R --> O4["Oportunidade<br/>Conferir o que aconteceu"]
    R --> O5["Oportunidade<br/>Recuperar-se de erro ou bloqueio"]
    R --> O6["Oportunidade<br/>Acessar com rapidez e data freshness"]

    O1 --> S1["Estado acompanhável da operação"]
    O2 --> S2["Posição completa<br/>bruto, líquido, impostos e data-base"]
    O3 --> S3["Vencimento, carência,<br/>liquidez e elegibilidade"]
    O4 --> S4["Histórico consolidado e conciliado"]
    O5 --> S5["Erro semântico<br/>motivo e próximo passo"]
    O6 --> S6["D0 incremental, cache com data freshness<br/>conhecido e observabilidade"]
```

### 13.6 Impact Mapping resumido

| Objetivo | Ator | Impacto esperado | Entrega que sustenta |
|---|---|---|---|
| NPS 90 | Cooperado | Percebe controle e transparência | Estado, líquido, datas e erro explicável |
| Captação +10% | Cooperado | Reaplica e mantém recursos por confiança | Posição confiável, histórico e informação de produto |
| Digital +25% | Cooperado | Conclui tarefas sem agência ou suporte | Jornada acompanhável e acionável |
| Menos reclamação | Cooperativa | Explica pendência sem retrabalho | Linha do tempo e estado compartilhado |
| Guardrails | Sistema | Reduz risco de conduta e supervisão | Transparência, elegibilidade e trilha de auditoria |

---

## 14. Escopo e não escopo

### 14.1 Escopo da solução

Dos itens abaixo, o **escopo mínimo** é o mesmo em todos os documentos — estado acompanhável (item 3), posição completa com data-base (itens 1 e 2) e erro semântico (item 5). A pré-validação mínima e a instrumentação mínima acompanham o escopo mínimo como sustentação obrigatória, sem fazer parte da lista: sem elas o erro semântico e a validação não se sustentam, mas o que não sai em nenhum cenário são os três itens nomeados. Histórico consolidado completo (item 4), informação de produto (item 6), D0/cache amplo (item 7, além do data-base e do estado provisório) e instrumentação ampla (item 8) são **incrementos condicionados**: entram depois do núcleo validado e conforme capacidade, e são os primeiros cortes se o trimestre apertar.

1. **Posição completa por operação e visão consolidada**
   - valor aplicado;
   - valor bruto atual;
   - juros acumulados;
   - IR e IOF;
   - valor líquido estimado;
   - rentabilidade percentual com definição explícita;
   - data-base da posição.

2. **Datas e elegibilidade**
   - data e hora da aplicação;
   - data completa de vencimento;
   - data de fim de carência;
   - situação de liquidez;
   - elegibilidade atual para resgate;
   - motivo e data de liberação quando não elegível.

3. **Estado acompanhável da operação**
   - solicitação recebida;
   - validação;
   - pendente de liquidação;
   - liquidada;
   - posição atualizada;
   - resgate pendente;
   - concluída;
   - rejeitada, falhou ou cancelada;
   - previsão e linha do tempo.

4. **Histórico consolidado**
   - aplicações, resgates, cancelamentos e eventos relevantes;
   - bruto, impostos e líquido;
   - status de cada movimentação;
   - filtros por produto, operação, tipo e período;
   - paginação e conciliação com posição.

5. **Erro semântico e pré-validação**
   - códigos estáveis por motivo;
   - mensagem compreensível;
   - indicação se é possível tentar novamente;
   - próximo passo;
   - identificador de correlação para suporte.

6. **Informação mínima de produto no contexto**
   - emissor/devedor;
   - garantia aplicável;
   - carência, vencimento e liquidez;
   - tributação e custos;
   - risco em linguagem simples;
   - diferença entre bruto e líquido.

7. **Data freshness e performance de leitura**
   - atualização D0 ou incremental onde for viável;
   - estado provisório enquanto a posição final não chega;
   - cache com data-base, TTL e invalidação;
   - observabilidade de latência, erro e idade do dado.

8. **Instrumentação**
   - eventos de jornada;
   - motivos de erro;
   - tempo até visibilidade;
   - idade da posição exibida;
   - contatos e reclamações relacionados;
   - sucesso de tarefa por canal, produto e cooperativa.

### 14.2 Não escopo inicial

- lançamento de Tesouro Direto, LF ou novos fundos;
- recomendação personalizada de produtos;
- resgate automático;
- agendamento completo de movimentações;
- redução definitiva do valor mínimo;
- simulador completo de cenários futuros;
- redesenho integral do aplicativo;
- alteração de regra de carência, liquidez ou liquidação;
- promessa de atualização em tempo real para todos os dados.

### 14.3 Fronteira importante

A solução não muda a natureza do produto. Se a LCI está em carência, ela continua em carência. Se a liquidação ocorre até as 17 horas, ela continua ocorrendo nesse prazo. O que muda é que regra, estado, previsão e consequência passam a ser visíveis e compreensíveis.

---

## 15. Modelo conceitual da solução

O modelo abaixo é conceitual. Ele define capacidades e responsabilidades, sem prescrever tecnologia específica antes do diagnóstico de arquitetura.

Visão em camadas, com as ligações entre os componentes: o core, a liquidação, `POSICAO` e `MOVIMENTO` alimentam o modelo canônico (estado, posição por lote, histórico, regras, cálculo e conciliação), que as APIs `/api/v2` (movimentar, posição, histórico, erro semântico, idempotência e cache com data-base) expõem ao canal, ao suporte e à cooperativa, todos com a mesma linha do tempo. A observabilidade (princípio 8: erro, latência e idade do dado) atravessa todas as camadas, na faixa à direita. O estado do pedido nasce dos eventos do core ou, se eles não chegarem a tempo, do Plano B (a API registra a fase mínima); a data-base nasce na carga e no cálculo; a idempotência é resolvida na API de movimentar. Neste desenho o suporte e a cooperativa leem a linha do tempo pela API de histórico.

![Arquitetura conceitual em camadas](../assets/diagramas/arquitetura-em-camadas.svg)

Detalhe das origens, do modelo e das saídas. É a versão simplificada do desenho em camadas acima (sem o Plano B nem a idempotência) e difere dele em dois pontos principais: a observabilidade aparece como elemento transversal, ligado às quatro camadas (e não como caixa dentro das APIs), e o suporte e a cooperativa leem a linha do tempo pela API de histórico, e não direto do estado e do histórico do modelo:

```mermaid
flowchart TB
    subgraph ORIGEM["Origem e operação atual"]
        CORE["Core e liquidação"]
        CARGA["Carga de posição D1 → D0/incremental"]
        POS["POSICAO"]
        MOV["MOVIMENTO"]
        EVT["Solicitação, liquidação,<br/>rejeição e cancelamento"]
    end

    subgraph MODELO["Modelo canônico de investimento"]
        ESTADO["Estado da operação"]
        POSICAO["Posição por operação/lote"]
        HIST["Histórico consolidado"]
        REGRA["Elegibilidade e regras"]
        CALC["Cálculo, impostos e data-base"]
        CONC["Conciliação e qualidade do dado"]
    end

    subgraph APIS["APIs e contrato"]
        API_POS["Posição e detalhe"]
        API_HIST["Histórico"]
        API_MOV["Aplicação, resgate e cancelamento"]
        ERRO["Erro semântico"]
        CACHE["Cache com data freshness conhecido"]
    end

    subgraph CONSUMO["Consumo"]
        IB["Internet banking"]
        APP["Mobile"]
        SUP["Suporte e cooperativa<br/>mesma linha do tempo"]
    end

    CORE --> EVT
    CARGA --> POS
    POS --> POSICAO
    MOV --> HIST
    EVT --> ESTADO
    REGRA --> ESTADO
    CALC --> POSICAO
    CONC --> POSICAO
    CONC --> HIST
    ESTADO --> API_POS
    POSICAO --> API_POS
    HIST --> API_HIST
    ESTADO --> API_MOV
    REGRA --> API_MOV
    ERRO --> API_MOV
    CACHE --> API_POS
    CACHE --> API_HIST
    OBS["Observabilidade transversal<br/>erro, latência e idade do dado"]
    OBS -.-> ORIGEM
    OBS -.-> MODELO
    OBS -.-> APIS
    OBS -.-> CONSUMO
    API_POS --> IB
    API_POS --> APP
    API_HIST --> IB
    API_HIST --> APP
    API_MOV --> IB
    API_MOV --> APP
    API_HIST --> SUP
```

### 15.1 Princípios de desenho

1. **Uma verdade operacional:** cooperado, canal, suporte e cooperativa enxergam o mesmo estado.
2. **Data-base sempre visível:** número sem data pode parecer atual quando não é.
3. **Provisório não é final:** estado pendente precisa ser rotulado e conciliado.
4. **Regra antes do erro:** elegibilidade deve ser conhecida antes da tentativa sempre que possível.
5. **Erro acionável:** toda falha relevante informa motivo, possibilidade de nova tentativa e próximo passo.
6. **Consolidado com detalhe:** visão total não pode esconder lotes com regras diferentes.
7. **Cache subordinado ao data freshness:** velocidade não pode custar confiança.
8. **Observabilidade desde o início:** sem medir erro, latência e idade do dado, não há como provar melhoria.

---

## 16. Estados da operação

### 16.1 Aplicação

#### Diagrama 3 — Máquina de estados da aplicação

Versão resumida em notação UML (bolinha cheia é o início; bolinha com anel é o fim; as notas amarelas explicam). Os nomes dos estados são os do contrato da API. Divergência ou falha de carga levam a `FALHOU`, que volta a `EM_VALIDACAO` só por nova tentativa segura e idempotente, e só antes da liquidação; não existe estado próprio de divergência:

![Máquina de estados do pedido de aplicação, em UML](../assets/diagramas/maquina-de-estados-pedido.svg)

Versão completa, em Mermaid:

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

**Retry só antes da liquidação:** `FALHOU → EM_VALIDACAO` vale apenas para falha pré-liquidação com `podeTentarNovamente=true`; depois de liquidada, divergência ou falha de carga aguarda conciliação, sem nova tentativa — retentar poderia duplicar uma aplicação que já liquidou (mesma regra do Plano B).

A máquina de estados deixa explícito o intervalo que hoje é opaco: entre aceitar a aplicação, liquidar e atualizar a posição. O cooperado não precisa esperar a posição final para saber que a operação existe; ele precisa enxergar em qual estado ela está e qual é a previsão do próximo passo.

| Estado | Significado | O que o cooperado deve ver |
|---|---|---|
| `SOLICITADA` | Pedido recebido pelo canal | Valor, produto, data/hora e previsão |
| `EM_VALIDACAO` | Regras e saldo estão sendo verificados | Que ainda não é confirmação final |
| `ACEITA_PENDENTE_LIQUIDACAO` | Pedido aceito, aguardando liquidação | Previsão de liquidação e possibilidade de cancelamento |
| `LIQUIDADA_PENDENTE_POSICAO` | Liquidação ocorreu, posição ainda não atualizou | Que o investimento existe e a posição está sendo atualizada |
| `ATIVA` | Posição visível e conciliada | Bruto, líquido, datas e elegibilidade |
| `REJEITADA` | Regra impediu a operação | Motivo e próximo passo |
| `FALHOU` | Falha técnica ou operacional | Se pode tentar novamente e identificador de suporte |
| `CANCELADA` | Cancelamento concluído | Data/hora e efeito no saldo |

### 16.2 Resgate

#### Diagrama 4 — Máquina de estados do resgate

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

No resgate, a máquina de estados separa o que hoje pode parecer igual para o cooperado: **pode resgatar e está pendente de liquidação** e **tentou resgatar e algo falhou**; o terceiro caso, **não pode resgatar ainda**, é a prévia com `elegivel: false`. Essa separação é essencial para transformar sensação de dinheiro preso em regra compreensível, previsão ou erro acionável. Os nomes são os do contrato da API (enum `estado` da solicitação). **Elegibilidade não é estado:** carência ou regra que impede o resgate aparece na prévia (`elegivel: false`, com motivo e data de liberação) e a tentativa de resgate recebe `409 PRODUTO_EM_CARENCIA`, sem criar solicitação. Cancelamento também não tem estado intermediário: quem grava primeiro, liquidação ou cancelamento, vence; se já liquidou, o cancelamento é recusado com motivo e a solicitação segue `LIQUIDADA`.

| Estado | Significado | O que o cooperado deve ver |
|---|---|---|
| `SOLICITADA` | Pedido recebido | Valor bruto, impostos estimados e líquido estimado |
| `EM_VALIDACAO` | Elegibilidade e saldo estão sendo verificados | Que ainda não é conclusão |
| `ACEITA_PENDENTE_LIQUIDACAO` | Resgate aceito, aguardando liquidação | Previsão de crédito/disponibilidade |
| `LIQUIDADA` | Valor liquidado conforme regra | Valor efetivado e data/hora |
| `REJEITADA` | Regra impediu o resgate | Motivo e próximo passo |
| `FALHOU` | Falha técnica ou operacional | Nova tentativa ou suporte |
| `CANCELADA` | Cancelamento registrado antes da liquidação | Efeito na posição |

### 16.3 Regras de comunicação de estado

- Nunca mostrar operação pendente como se fosse posição final.
- Nunca esconder operação aceita apenas porque a carga de posição ainda não chegou.
- Mostrar previsão como previsão, não como garantia quando houver dependência operacional.
- Explicar fim de semana, feriado e janela de liquidação em linguagem simples.
- Manter linha do tempo acessível no histórico.
- Permitir que suporte localize a operação por identificador de correlação.
- Se faltar movimento correspondente depois da janela (Plano B, sem eventos do core), a solicitação segue em `FALHOU`, sem estado novo, com o código `MOVIMENTO_NAO_CONFIRMADO` (proposto) e alerta operacional; nunca sucesso presumido. `FALHOU` com `MOVIMENTO_NAO_CONFIRMADO` não é retentável: aguarda conciliação (`podeTentarNovamente: false`), para não duplicar uma aplicação que pode ter liquidado. É a exceção à volta de `FALHOU` para `EM_VALIDACAO` por nova tentativa segura.
- Na janela das 17:00 às 17:59, expor `podeCancelar` e o estado atual: cancelamento só é concluído se registrado antes da liquidação, em transição atômica; se já liquidou, recusar com motivo e mostrar a posição ou o caminho de resgate (premissa da seção 6.1).

---

## 17. Contrato de dados necessário

### 17.1 Posição e detalhe

| Campo conceitual | Origem provável | Observação |
|---|---|---|
| Identificador da operação | `POSICAO` / core | Chave estável por lote |
| Produto e nome | `POSICAO` / catálogo | RDC, LCI ou LCA e identificação da emissão |
| Cooperativa e conta | `POSICAO` | Necessário para autorização e contexto |
| Data/hora da aplicação | `POSICAO` | Ajuda imposto, carência e histórico |
| Valor aplicado | `POSICAO` / `MOVIMENTO` | Definir efeito de aportes e resgates parciais |
| Valor bruto atual | `POSICAO` | Com data-base |
| Juros acumulados | `POSICAO` | Separar de principal |
| IR e IOF | `POSICAO` | Estimado ou efetivo, com definição |
| Valor líquido estimado | `POSICAO` / cálculo | Explicar premissa e elegibilidade |
| Rentabilidade percentual | Derivada | Definir período, bruto/líquido e método |
| Indexador e percentual | `POSICAO` | Explicar em linguagem simples no canal |
| Taxa anual | `POSICAO` | Não confundir taxa contratada com rentabilidade realizada |
| Data de vencimento | `POSICAO` | Data completa |
| Fim da carência | `POSICAO` | Data completa |
| Liquidez e elegibilidade | Regra de produto | Estado atual e motivo |
| Data-base da posição | `POSICAO` / carga | Obrigatória para confiança |
| Estado da operação | Novo modelo de estado | Solicitação, liquidação e atualização |
| Previsão de atualização/liquidação | Regra operacional | Com fuso e calendário |

### 17.2 Histórico

| Campo conceitual | Origem provável | Observação |
|---|---|---|
| Identificador da movimentação | `MOVIMENTO` / novo registro | Correlação com operação |
| Data/hora | `MOVIMENTO` | Separar solicitação, liquidação e lançamento |
| Tipo e descrição | `MOVIMENTO` | Aplicação, resgate, cancelamento, vencimento |
| Produto e operação | `MOVIMENTO` | Permitir filtro e detalhe |
| Quantidade e PU | `MOVIMENTO` | Útil para conferência, sem sobrecarregar linguagem |
| Valor bruto | `MOVIMENTO` | Antes de impostos/custos |
| IR e IOF | `MOVIMENTO` | Quando aplicável |
| Valor líquido | `MOVIMENTO` | Valor efetivamente movimentado |
| Status | Novo modelo de estado | Pendente, concluído, rejeitado, falhou, cancelado |
| Motivo e próximo passo | Regra/erro semântico | Para rejeições e falhas |

### 17.3 Títulos disponíveis e informação de produto

Para decidir antes de aplicar, o contrato de títulos disponíveis precisa evoluir além de nome, mínimo, taxa e indexador. Campos conceituais:

- valor mínimo e máximo, se houver;
- data de vencimento ou prazo;
- carência;
- liquidez após carência;
- tributação aplicável;
- custos;
- garantia;
- risco em linguagem simples;
- emissor/devedor;
- janela de aplicação e liquidação;
- elegibilidade do cooperado;
- motivo de indisponibilidade, quando aplicável.

Isso não substitui simulador, mas evita que a escolha seja feita apenas por taxa bruta.

---

## 18. Erros, elegibilidade e próximos passos

### 18.1 Taxonomia mínima de erro

| Categoria | Exemplos | Comportamento esperado |
|---|---|---|
| Validação do pedido | Valor inválido, produto inexistente | Corrigir campo e tentar novamente |
| Saldo e limite | Saldo insuficiente, limite excedido | Mostrar condição e alternativa segura |
| Valor mínimo | Abaixo do mínimo do produto/cooperativa | Mostrar mínimo e valor faltante |
| Carência/liquidez | Produto ainda não elegível | Mostrar data de liberação |
| Janela operacional | Fora do horário ou dia útil | Mostrar próxima janela e previsão |
| Produto indisponível | Emissão encerrada ou suspensa | Mostrar alternativas sem recomendação indevida |
| Falha temporária | Timeout, indisponibilidade | Indicar nova tentativa e preservar idempotência |
| Falha definitiva | Rejeição operacional | Explicar motivo e canal de suporte |
| Segurança/autorização | Sessão ou permissão insuficiente | Reautenticar ou buscar suporte sem vazar dado |

### 18.2 Estrutura conceitual da resposta de erro

```json
{
  "codigo": "PRODUTO_EM_CARENCIA",
  "mensagem": "Este investimento ainda está em carência.",
  "detalhe": "O resgate estará disponível a partir de 06/01/2027.",
  "podeTentarNovamente": false,
  "proximoPasso": "AGUARDAR_DATA_LIBERACAO",
  "dataLiberacao": "2027-01-06",
  "idCorrelacao": "exemplo-de-identificador"
}
```

O exemplo é ilustrativo. O ponto decisivo é que código, mensagem, detalhe, possibilidade de nova tentativa e próximo passo façam parte do contrato.

### 18.3 Pré-validação

Sempre que possível, o sistema deve informar antes da confirmação:

- se o cooperado tem saldo;
- se o valor atinge o mínimo;
- se o produto está disponível;
- qual é a janela de liquidação;
- qual é a carência;
- se o resgate é elegível;
- qual é o líquido estimado do resgate;
- quais impostos e custos incidem.

Pré-validação reduz erro evitável e transforma bloqueio surpresa em decisão informada.

### 18.4 Idempotência e segurança da repetição

Aplicação, resgate e cancelamento precisam de proteção contra duplicidade quando houver timeout ou nova tentativa. O cooperado não deve correr risco de aplicar ou resgatar duas vezes porque a tela travou.

---

## 19. Performance, data freshness e cache

### 19.1 Separar três problemas diferentes

1. **Latência:** quanto tempo a API demora para responder;
2. **Disponibilidade:** se a API responde em horários de pico;
3. **Data freshness:** há quanto tempo o dado retornado foi atualizado; a métrica é a idade/defasagem do dado (data age/lag), exibida ao canal como data-base.

Uma API rápida pode retornar dado velho. Uma API atual pode ser lenta. A solução precisa medir e tratar os três.

#### Diagrama 5 — Linha do tempo entre ação, liquidação e visibilidade

```mermaid
sequenceDiagram
    actor Cooperado
    participant Canal as Canal digital
    participant API as APIs de investimento
    participant Core as Core e liquidação
    participant Posicao as Posição e histórico

    Cooperado->>Canal: Solicita aplicação ou resgate
    Canal->>API: Envia solicitação idempotente
    API->>Core: Valida regra, saldo, carência e janela
    Core-->>API: Aceita, rejeita ou falha com motivo
    API-->>Canal: Estado + previsão + próximo passo
    Canal-->>Cooperado: Operação visível como pendente
    Core->>Core: Liquidação até as 17h ou próxima janela
    Core-->>API: Evento de liquidação, rejeição ou falha
    API->>Posicao: Atualiza estado e concilia posição
    Posicao-->>API: Posição com data-base
    API-->>Canal: Estado final + bruto, líquido e histórico
    Canal-->>Cooperado: Investimento acompanhável e conferível
```

O diagrama mostra o ponto decisivo da solução: a visibilidade não precisa esperar a posição final. Assim que a operação é aceita, ela já pode aparecer como pendente, com previsão e estado. A posição final entra depois, conciliada e com data-base.

### 19.2 Direção de evolução

- Instrumentar latência, erro e saturação por endpoint;
- identificar gargalo antes de prescrever cache ou escala;
- criar modelo de leitura otimizado para posição e histórico, se necessário;
- atualizar estado da operação de forma incremental;
- evoluir carga de posição para D0 ou projeção mais frequente onde for viável;
- usar cache apenas com data-base, TTL, invalidação e monitoramento de idade;
- testar carga nos horários e volumes de pico;
- degradar com transparência: se o dado estiver atrasado, mostrar data-base e estado.

### 19.3 Regra para cache

Cache é aceitável para conteúdo estável e leitura frequente. Para posição e estado, ele precisa obedecer a regras claras:

- invalidar após aplicação, resgate, cancelamento e atualização de posição;
- não esconder operação recém-aceita;
- expor data-base ao canal;
- monitorar idade máxima do dado servido;
- ter comportamento definido quando a origem estiver indisponível.

### 19.4 Meta de experiência, sem inventar SLA

Os materiais não trazem SLA atual. Portanto, esta etapa não inventa números de latência ou disponibilidade. A validação deve definir metas a partir de linha de base, volume de pico e expectativa dos canais.

---

## 20. Implantação em fatias

A solução é estrutural, mas não deve ser entregue como um bloco único no fim do trimestre. O fatiamento abaixo organiza valor e aprendizado sem transformar a proposta em várias soluções desconectadas: a Fatia 1 entrega o escopo mínimo; as Fatias 2 e 3 são incrementos condicionados à validação do núcleo e à capacidade restante.

### Fatia 0 — Diagnóstico e contrato

**Objetivo:** reduzir incerteza antes de comprometer escopo.

- medir linha de base de erro, latência, disponibilidade, data freshness (idade/defasagem do dado), abandono, contato e reclamação;
- validar qualidade e cálculo de `POSICAO` e `MOVIMENTO`;
- mapear regras por produto e cooperativa;
- definir estados, taxonomia de erro e contrato de API;
- confirmar prazo e esforço do ponto de auditoria;
- alinhar exibição mínima nos canais e roteiro de suporte.

**Saída:** escopo do MVP, riscos, dependências e critérios de aceite.

### Fatia 1 — Confiança mínima pós-aplicação

**Objetivo:** eliminar a sensação de dinheiro desaparecido.

- estado acompanhável de aplicação e resgate;
- operação aceita visível antes da posição final;
- previsão de liquidação e atualização;
- posição com bruto, líquido, impostos, vencimento, carência e data-base;
- erro semântico para principais motivos;
- linha do tempo para cooperado e suporte.

**Valor:** ataca invisibilidade, líquido ausente, vencimento incompleto e erro genérico.

### Fatia 2 — Conferência e data freshness

**Objetivo:** permitir reconstruir e confiar na trajetória do investimento.

- histórico consolidado com status, filtros e paginação;
- conciliação entre movimentação, posição e estado;
- D0 (só se `T03` provar viabilidade) ou atualização incremental da posição;
- cache seguro para consulta;
- observabilidade de idade do dado e performance em pico.

**Valor:** ataca histórico incompleto, atraso e lentidão com controle de data freshness.

### Fatia 3 — Decisão mais informada

**Objetivo:** melhorar escolha e planejamento sobre base confiável.

- informação padronizada de produto;
- comparação por prazo, carência, liquidez, imposto e líquido;
- rentabilidade percentual e comparação com CDI com método explícito;
- alertas de vencimento e fim de carência;
- base para simulador responsável.

**Valor:** prepara captação mais qualificada sem vender apenas por taxa bruta.

### Mapa: fatias × ondas do trimestre

Este mapa só relaciona cada fatia à onda do plano de trabalho (`handoff/tradeoff-backlog.md`, seção 7); **não cria escopo novo**. O que entra no trimestre é decidido pelas ondas e pelos cenários de capacidade, não pelas fatias.

| Fatia | Onda correspondente | Diferença registrada |
|---|---|---|
| 0 · Diagnóstico e contrato | Onda 0 · Proteger e medir | Sem diferença relevante |
| 1 · Confiança mínima pós-aplicação | Onda 1 · Visível e acompanhável | O erro semântico está na Fatia 1, mas sua entrega (US5) fica na Onda 2; a Onda 0 só padroniza a taxonomia |
| 2 · Conferência e data freshness | Ondas 1 e 2 | Dividida: D0 (só se `T03` provar) e conferência mínima na Onda 1; histórico, cache com condições e performance na Onda 2. A prévia da operação (US4) não está nas fatias e entra na Onda 2 |
| 3 · Decisão mais informada | Onda 3 · Decidir, pilotar e expandir | Só a comparação de títulos (US6) entra no trimestre. A informação padronizada de produto cabe só como o catálogo de campos comparáveis da US6: preparada desde a Onda 0 e promovida na Onda 3 quando `T06` fechar; conteúdo além disso fica fora. **Os alertas de vencimento e fim de carência ficam fora do trimestre**, assim como a base para o simulador; a comparação com CDI depende de `T06` |

### 20.1 Implantação gradual

A liberação deve ser gradual, por exemplo:

- grupo piloto de cooperativas;
- percentual de cooperados;
- produto ou canal específico;
- monitoramento de erro, reclamação, divergência de saldo e contato;
- critério de pausa ou reversão se houver inconsistência financeira.

Em produto financeiro, rollout gradual não é burocracia: é controle de risco.

---

## 21. Riscos da solução escolhida

| Risco | Consequência | Mitigação |
|---|---|---|
| Escopo crescer demais | Nada é entregue no trimestre | MVP focado em estado, posição completa e erro semântico; não escopo explícito |
| Valor líquido calculado incorretamente | Perda de confiança e risco de conduta | Definição, testes, reconciliação e rotulagem como estimativa quando aplicável |
| Estado provisório confundir cooperado | Expectativa de dinheiro já liquidado | Linguagem clara, linha do tempo e previsão separada de conclusão |
| Duplicidade entre pendente e posição | Saldo errado | Chave de correlação, conciliação e testes de transição |
| Cache servir dado velho | Sensação de atraso persiste | Data-base, TTL, invalidação e monitoramento de idade |
| Performance piorar com mais campos | Lentidão em pico | Modelo de leitura, paginação, teste de carga e observabilidade |
| Canal não exibir novos dados | API pronta sem valor percebido | Contrato de experiência e aceite conjunto com canais |
| Regras variarem por cooperativa | Exceções e inconsistência | Parametrização e piloto com singulares diferentes |
| Suporte não acompanhar mudança | Atendimento contradiz o aplicativo | Mesma linha do tempo, treinamento e roteiros |
| Auditoria externa consumir capacidade | Atraso ou conflito de prioridade | Esclarecer prazo/consequência e proteger compromisso conforme risco |
| Informação de produto virar recomendação indevida | Risco de suitability | Separar educação/comparação de recomendação personalizada |
| Exposição indevida de dados | Risco de privacidade e segurança | Autorização por cooperado/conta, auditoria e minimização |

### Risco principal

O maior risco não é técnico isolado; é **prometer transparência e entregar número ou estado inconsistente**. Por isso, qualidade de dado, cálculo, conciliação e linguagem são parte central da solução, não detalhes posteriores.

---

## 22. Validação inicial da decisão

A validação completa será detalhada na próxima tarefa do case. Nesta etapa, ficam definidos os sinais que confirmariam ou refutariam a escolha.

### 22.1 Sinais de que a solução ataca o problema

- redução de contatos do tipo “cadê meu dinheiro”;
- redução de reclamações por invisibilidade e atraso;
- redução de erro genérico e aumento de erro com motivo acionável;
- menor tempo entre aplicação e visibilidade acompanhável;
- menor idade média e máxima da posição exibida;
- maior sucesso em consultar líquido, vencimento e carência;
- maior sucesso em resgatar ou entender por que não pode resgatar;
- redução de abandono em acompanhar e resgatar;
- melhora de NPS de renda fixa;
- aumento de uso digital bem-sucedido;
- reaplicação e captação líquida sem aumento de reclamação.

### 22.2 Sinais de alerta

- aumento de divergência entre posição exibida e saldo conciliado;
- cooperados interpretando estado pendente como liquidação;
- aumento de contatos por líquido diferente do esperado;
- cache aumentando idade do dado;
- performance piorando em pico;
- cooperativas criando orientações divergentes;
- captação subindo com aumento de resgate precoce ou reclamação.

### 22.3 Experimentos e validações antes de escalar

- teste de compreensão com cooperados sobre bruto, líquido, carência e estado;
- piloto em cooperativas selecionadas;
- comparação antes/depois e, quando possível, grupo de controle;
- teste de carga em cenário de pico;
- reconciliação amostral entre posição, movimentação e conta;
- validação de textos com compliance e suporte;
- monitoramento de guardrails durante rollout.

---

## 23. Relação com metas e guardrails

### 23.1 Guardrails

A solução protege guardrails ao:

- tornar acesso e bloqueio ao dinheiro explicáveis;
- reduzir invisibilidade e reclamação;
- expor custo, imposto, risco e carência;
- separar educação de recomendação;
- criar trilha de estado e correlação para suporte e auditoria;
- evitar promessa de liquidez fora da regra.

### 23.2 NPS 90

NPS 90 exige reduzir detração estrutural. As causas mais incompatíveis com essa meta são perda de controle sobre o dinheiro, erro sem explicação e invisibilidade da posição. A solução ataca diretamente essas causas.

Ela não garante NPS 90 sozinha. Performance, atendimento, preço/taxa, prateleira e experiência geral do aplicativo também influenciam. Mas sem confiança na posição, a meta fica muito improvável.

### 23.3 Captação de renda fixa +10%

A contribuição para captação é principalmente indireta e sustentável:

- cooperado que enxerga e entende o investimento tende a manter e reaplicar;
- menor frustração pós-aplicação reduz resgate por insegurança;
- informação de líquido, prazo e carência melhora qualidade da decisão;
- histórico e rentabilidade ajudam planejar nova aplicação;
- base confiável permite simulador e comparação responsáveis depois.

A solução não ataca diretamente valor mínimo nem cria novo produto. Por isso, se a meta de captação exigir crescimento rápido de novos investidores, ticket e simulador devem ser os próximos incrementos avaliados, depois da base de confiança.

### 23.4 Canais digitais +25%

A solução contribui diretamente ao aumentar sucesso da tarefa digital:

- consultar sem depender de suporte;
- acompanhar pendência sem ir à cooperativa;
- entender bloqueio sem abrir reclamação;
- conferir histórico sem solicitar extrato por e-mail;
- resgatar ou aguardar liberação com previsão clara.

O indicador relevante não deve ser apenas acesso ao aplicativo, mas tarefa concluída com confiança.

---

## 24. O que fica no backlog

Depois da base de posição confiável, a ordem natural de evolução a avaliar é:

1. **Simulador responsável** de aplicação e resgate, usando líquido, imposto, carência e premissas explícitas;
2. **Comparação padronizada** entre RDC, LCI e LCA e com CDI, sem induzir escolha apenas por taxa bruta;
3. **Alertas** de vencimento, fim de carência e mudança de estado;
4. **Revisão de valor mínimo** com análise de demanda, funding, custo e segmentação;
5. **Agendamento** de movimentações com regras claras de execução e cancelamento;
6. **Recomendação** apenas com suitability, governança e monitoramento de conduta;
7. **Novos produtos** somente após avaliar demanda, risco, funding, operação e capacidade;
8. **Resgate automático** apenas com autorização, limites, imposto, carência e prevenção de saída indesejada muito bem desenhados.

Essa sequência não é ainda a ordenação final do backlog trimestral. Ela mostra dependências de produto: primeiro confiança e estado; depois decisão assistida, conveniência e expansão.

---

## 25. Conclusão

As restrições do case mostram um sistema em que parte do dado existe, mas não chega ao cooperado de forma completa, atualizada e compreensível. A carga D1, a liquidação em janela, o erro genérico, a baixa performance e o backlog cheio tornam inviável tratar cada dor como funcionalidade isolada.

Entre as oito alternativas, mais o plano atual como referência, **posição confiável e acompanhável de renda fixa** é a solução priorizada porque ataca o mecanismo central, protege guardrails, melhora a jornada pós-aplicação, reorganiza itens já existentes do backlog e cria base para captação e digital sustentáveis.

A decisão pode ser resumida assim:

> **Não começar por vender mais produto. Começar por provar, com estado, dado, data-base e linguagem clara, onde está o dinheiro do cooperado, quanto ele vale líquido, quando pode ser usado e o que acontece em cada etapa.**

Essa é a fundação para NPS, captação e canal digital deixarem de ser metas concorrentes e passarem a ser resultados da mesma confiança.
