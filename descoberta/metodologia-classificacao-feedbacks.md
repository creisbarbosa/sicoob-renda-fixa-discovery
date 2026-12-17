# Metodologia de classificação e categorização de feedbacks

> **Antes de ler:** Este documento explica **como** os 26 feedbacks foram classificados: quais critérios, em que ordem e quais cuidados para não tirar conclusões fortes demais de uma amostra pequena. O resultado está em `analise-classificacao-feedbacks.md`. Termos no [glossário](../entrega/glossario.md).

## Case de Analista de Produtos Sênior (Investimentos) — renda fixa em sistema cooperativo

**Sistema fictício analisado:** SISCOOP TOP BRASIL
**Produtos em foco:** RDC, LCI e LCA
**Corpus:** 26 feedbacks de cooperados e 11 sugestões de cooperativas
**Versão:** 1.1 — 14/12/2026
**Status:** metodologia definida antes da aplicação ao corpus; frameworks complementares incorporados na versão 1.1

> Este documento registra a metodologia adotada para classificar e categorizar os feedbacks do case. Ele foi escrito **antes** da classificação item a item, para que as decisões de análise não sejam ajustadas retroativamente para favorecer uma solução previamente desejada. A aplicação desta metodologia e os resultados da análise serão registrados em documento separado.

---

## Sumário

1. [Propósito](#1-propósito)
2. [Perguntas que a classificação deve ajudar a responder](#2-perguntas-que-a-classificação-deve-ajudar-a-responder)
3. [Princípios metodológicos](#3-princípios-metodológicos)
4. [Objetivos da empresa e lógica de priorização](#4-objetivos-da-empresa-e-lógica-de-priorização)
5. [Unidade de análise e tratamento do corpus](#5-unidade-de-análise-e-tratamento-do-corpus)
6. [Modelo de classificação em cinco camadas](#6-modelo-de-classificação-em-cinco-camadas)
7. [Codebook](#7-codebook)
8. [Severidade, recorrência e confiança](#8-severidade-recorrência-e-confiança)
9. [Relação com os objetivos da empresa](#9-relação-com-os-objetivos-da-empresa)
10. [Processo de aplicação](#10-processo-de-aplicação)
11. [Regras de decisão para casos ambíguos](#11-regras-de-decisão-para-casos-ambíguos)
12. [Exemplos de fronteira](#12-exemplos-de-fronteira)
13. [Síntese: da classificação ao problema raiz](#13-síntese-da-classificação-ao-problema-raiz)
14. [Controles de qualidade](#14-controles-de-qualidade)
15. [Limitações](#15-limitações)
16. [Estrutura de registro de cada item](#16-estrutura-de-registro-de-cada-item)
17. [Produtos esperados da análise](#17-produtos-esperados-da-análise)
18. [Registro de decisões metodológicas](#18-registro-de-decisões-metodológicas)
19. [Frameworks complementares de design thinking e produto](#19-frameworks-complementares-de-design-thinking-e-produto)

---

## 1. Propósito

A classificação dos feedbacks não tem como objetivo separar relatos em “bons” e “ruins”, nem agrupar frases apenas por semelhança de palavras. Seu propósito é transformar evidências qualitativas heterogêneas em uma base de decisão coerente para o trabalho de produto.

Neste case, classificar bem significa conseguir distinguir:

- o que foi efetivamente dito pelo cooperado ou pela cooperativa;
- qual dor ou consequência esse relato evidencia;
- em qual etapa da jornada o problema aparece;
- qual mecanismo pode estar produzindo aquela dor;
- quais objetivos da empresa são afetados e por qual caminho causal;
- o quanto a evidência disponível sustenta cada interpretação;
- o que ainda falta saber antes de priorizar uma solução.

A metodologia foi desenhada para evitar quatro erros frequentes:

1. **Confundir sintoma com causa** — por exemplo, tratar “retorna erro” como diagnóstico técnico;
2. **Confundir pedido com problema** — por exemplo, tratar “disponibilizar Tesouro Direto” como prova de uma dor específica da jornada atual;
3. **Confundir recorrência na amostra com prevalência na base** — os relatos mostram existência de dor, mas não informam quantos cooperados são afetados;
4. **Confundir impacto em meta com carimbo genérico** — marcar quase tudo como “afeta NPS, captação e digital” elimina o poder de priorização da análise.

---

## 2. Perguntas que a classificação deve ajudar a responder

A classificação é um meio, não um fim. Ela deve alimentar diretamente as decisões do case:

1. Qual é o **problema raiz** que explica o maior conjunto de sintomas?
2. Quais são as principais dores dos **cooperados**?
3. Quais são as principais dores das **cooperativas singulares**?
4. O que é sintoma, dor, causa provável e pedido de solução disfarçado?
5. Quais restrições técnicas, operacionais, regulatórias e de capacidade são relevantes?
6. Quais soluções candidatas merecem ser consideradas?
7. Por quais critérios explícitos **uma única solução** será priorizada?
8. Como validar se a solução resolve o problema?
9. O que entra, o que sai e o que muda de ordem no backlog trimestral?
10. Quais riscos a priorização cria e quais guardrails precisam ser monitorados?

Se uma categoria não ajuda a responder a nenhuma dessas perguntas, ela provavelmente é ruído taxonômico e deve ser removida ou simplificada.

---

## 3. Princípios metodológicos

### 3.1 Evidência antes de interpretação

A frase original deve ser preservada literalmente. Toda interpretação deve ser registrada separadamente, de modo que seja possível auditar o caminho:

```text
citação original → código atribuído → inferência → evidência de apoio → evidência faltante
```

Nenhuma conclusão deve depender de uma paráfrase que já embuta a interpretação do analista.

### 3.2 Dimensões independentes, não gaveta única

Um mesmo feedback pode envolver, ao mesmo tempo, uma etapa da jornada, uma dor, um mecanismo técnico, um risco de conduta e um impacto em mais de uma meta. Forçar uma única categoria destruiria justamente a lógica causal que se quer descobrir.

Por isso, a classificação usa **dimensões independentes**. Dentro de cada dimensão, as categorias devem ser claras e minimamente sobrepostas. Entre dimensões, múltiplas marcações são permitidas, com distinção entre código **primário** e **secundário** quando necessário.

### 3.3 Separar corpora com atores diferentes

Os 26 feedbacks de cooperados e as 11 sugestões de cooperativas formam dois corpora distintos:

- o cooperado relata, em geral, experiência vivida, percepção ou desejo;
- a cooperativa pode relatar dor observada na ponta, necessidade operacional própria, pedido de funcionalidade ou desejo de ampliação de prateleira.

Os dois corpora serão classificados com o mesmo modelo conceitual, mas **não serão somados como se fossem uma única população**. A comparação entre eles será feita por triangulação: onde os dois atores apontam para o mesmo mecanismo, a evidência ganha força; onde divergem, a divergência também é informação.

### 3.4 Não transformar hipótese em fato

Quando um relato admite mais de uma explicação, todas as alternativas plausíveis devem ser registradas, com nível de confiança e evidência faltante. A categoria residual **“não classificável com a evidência atual”** é preferível a uma interpretação forçada.

### 3.5 Classificar mecanismos, não apenas temas

Agrupar por tema superficial — por exemplo, “reclamações sobre aplicativo” — não orienta decisão. O agrupamento decisivo é por **mecanismo**: aquilo que, se corrigido, faria a dor desaparecer ou diminuir de forma relevante.

Para identificar o mecanismo primário, aplica-se o **teste "se corrigíssemos só isso, a dor sumiria?"**:

> Se corrigíssemos apenas este mecanismo, a dor relatada desapareceria ou diminuiria de forma decisiva?

Se a resposta for negativa, o mecanismo pode ser secundário, sintoma ou apenas correlação.

### 3.6 Objetivos da empresa como lógica causal, não como etiqueta

Cada item deve ser relacionado às metas por um caminho causal explícito, indicando direção, distância e horizonte do efeito. Não basta afirmar que algo “impacta o NPS”.

### 3.7 Sem números que fingem ser exatos

O corpus é qualitativo e pequeno. Não serão criados escores compostos por multiplicação de notas arbitrárias. Severidade, recorrência e confiança serão tratadas separadamente, com escalas ordinais definidas e justificativa textual.

### 3.8 Rastreabilidade e reversibilidade

Toda decisão de classificação deve poder ser revisitada. Mudanças no codebook durante a aplicação devem ser registradas, e itens já classificados devem ser revistos quando uma definição mudar.

---

## 4. Objetivos da empresa e lógica de priorização

O enunciado do case define três metas simultâneas para o ano:

| Meta | Valor | Natureza |
|---|---:|---|
| Experiência digital | NPS 90 | Resultado percebido pelo cooperado |
| Captação de renda fixa | +10% | Resultado de negócio |
| Uso de canais digitais | +25% | Resultado de comportamento e adoção |

Essas metas não serão tratadas como três etiquetas equivalentes. A lógica adotada é hierárquica:

### 4.1 Guardrails primeiro

Confiança, conduta, acesso do cooperado ao próprio dinheiro, transparência de custos e riscos, reclamações regulatórias e pontos de auditoria são **guardrails**. Eles não devem ser sacrificados em nome de captação ou adoção digital.

Uma solução que aumenta captação gerando produto mal compreendido, recomendação inadequada ou reclamação posterior não é uma boa solução, ainda que mova uma meta no curto prazo.

### 4.2 Sucesso da jornada como mecanismo

O mecanismo que produz experiência é o cooperado conseguir, pelo canal digital:

1. descobrir e entender o produto;
2. comparar alternativas;
3. aplicar sem erro;
4. enxergar e acompanhar o investimento;
5. resgatar quando a regra permite;
6. conferir o histórico e confiar no registro.

Falhas nesse mecanismo são candidatas naturais a problema raiz porque afetam, em cadeia, percepção, comportamento e negócio.

### 4.3 NPS como resultado percebido

O NPS mede a consequência percebida da experiência. Ele é essencial como meta, mas não explica a causa. Um NPS de 90 é extremamente alto e exige quase ausência de detratores; portanto, dores recorrentes de bloqueio, invisibilidade do dinheiro e erro tendem a ser incompatíveis com a meta.

### 4.4 Captação e adoção digital como resultados

Captação líquida de renda fixa e ampliação do uso de canais digitais são resultados de negócio e comportamento. Eles importam para a priorização, mas devem ser lidos junto com guardrails e sucesso da jornada.

A pergunta de priorização, portanto, não é apenas “o que aumenta captação?”, e sim:

> O que remove a causa que hoje impede o cooperado de investir, acompanhar e resgatar com confiança pelo canal digital, de forma compatível com conduta, operação e capacidade do trimestre?

---

## 5. Unidade de análise e tratamento do corpus

### 5.1 Corpus

| Corpus | Quantidade | Fonte | Tratamento |
|---|---:|---|---|
| Feedbacks de cooperados | 26 | Arquivo de feedbacks dos cooperados | Classificação item a item |
| Sugestões de cooperativas | 11 | Arquivo de sugestões das cooperativas | Classificação item a item, sem somar contagens ao corpus de cooperados |

Materiais de apoio para corroboração e análise de restrições:

- enunciado do case;
- documentação das APIs de renda fixa;
- estrutura das tabelas `MOVIMENTO` e `POSICAO`;
- backlog trimestral já planejado.

### 5.2 Unidade de análise

A unidade inicial é cada item numerado do corpus. Contudo, um item pode conter mais de uma afirmação. Nesses casos:

- o item original é preservado com seu identificador;
- afirmações compostas são decompostas em subafirmações;
- cada subafirmação pode receber códigos próprios;
- a síntese do item registra a relação entre as subafirmações.

Exemplo conceitual: “o processo é confuso, demorado e faltam informações” contém pelo menos três sinais distintos — compreensão, tempo/esforço e suficiência de informação — que não devem ser reduzidos a um único código genérico.

### 5.3 Preservação do texto original

Erros de digitação, termos imprecisos e nomes de produtos usados pelo cooperado devem ser preservados na citação. Se um cooperado diz “CDB 2029” em um sistema cooperativo cujo produto em foco é RDC, isso também é evidência: pode indicar confusão de nomenclatura, comparação com banco ou falta de clareza de produto. A correção terminológica pertence à interpretação, não à citação.

---

## 6. Modelo de classificação em cinco camadas

Cada item será analisado em cinco camadas. As camadas separam evidência, experiência, mecanismo, consequência e qualidade da inferência.

### Camada 1 — Natureza da evidência

O que o item é, do ponto de vista do discurso:

- observação de fato;
- sintoma relatado;
- emoção ou percepção;
- pedido de funcionalidade;
- pedido de prateleira;
- comparação com concorrente ou referência externa;
- relato de incidente ou risco;
- sugestão operacional da cooperativa.

Um item pode ter natureza primária e secundária. Por exemplo, uma reclamação pode relatar um sintoma e expressar perda de confiança.

### Camada 2 — Ator, jornada e dor

Quem é afetado, onde a jornada quebra e qual é a consequência para essa pessoa ou instituição:

- ator afetado;
- etapa da jornada;
- tarefa que o ator tenta realizar;
- dor ou consequência observável;
- necessidade subjacente, quando puder ser inferida com segurança.

### Camada 3 — Mecanismo provável

Qual mecanismo pode estar produzindo a dor. É a camada mais importante para chegar ao problema raiz e à solução priorizada.

Os mecanismos devem ser formulados em nível acionável: nem tão genéricos que não orientem decisão (“aplicativo ruim”), nem tão específicos que pressuponham uma implementação (“criar botão X”).

### Camada 4 — Consequência para objetivos e guardrails

Como o item se relaciona com:

- guardrails de confiança, conduta, acesso ao dinheiro e auditoria;
- sucesso da jornada;
- NPS;
- captação líquida de renda fixa;
- adoção de canais digitais;
- operação e custo de atendimento da cooperativa.

Para cada relação relevante, registram-se direção, caminho causal, distância e horizonte.

### Camada 5 — Qualidade da evidência

O quanto a interpretação é sustentada:

- evidência direta no relato;
- corroboração nos materiais do case, como APIs, tabelas e backlog;
- inferência do analista;
- hipóteses alternativas;
- evidência faltante;
- nível de confiança.

---

## 7. Codebook

O codebook define as categorias antes da aplicação. Ele pode ser refinado após um piloto, desde que as mudanças sejam registradas e aplicadas retroativamente aos itens já classificados.

### 7.1 Natureza da evidência

| Código | Definição | Entra | Não entra |
|---|---|---|---|
| `OBSERVACAO` | Relato de fato ou estado percebido | “Só consigo saber o ano de vencimento” | Pedido de nova funcionalidade |
| `SINTOMA` | Manifestação visível de um problema | “Tento resgatar e retorna erro” | Causa técnica presumida |
| `PERCEPCAO` | Emoção, julgamento ou sensação | “Cadê meu dinheiro?”, “fui enganado” | Fato operacional comprovado |
| `PEDIDO_FUNCIONALIDADE` | Solicitação de capacidade na jornada atual | Alertas, filtros, histórico, agendamento | Novo produto de investimento |
| `PEDIDO_PRATELEIRA` | Solicitação de novo produto ou ampliação de oferta | Tesouro Direto, LF, novos fundos | Correção de erro em RDC, LCI ou LCA |
| `COMPARACAO` | Referência a experiência externa percebida como melhor | “Copiem o aplicativo do Sicoob” | Descrição detalhada de uma dor específica |
| `INCIDENTE_RISCO` | Evento com implicação de confiança, conduta ou supervisão | Reclamação no BACEN | Insatisfação genérica sem evento |
| `SUGESTAO_OPERACIONAL` | Proposta vinda da cooperativa sobre operação ou atendimento | Recomendação de produtos, resgate automático | Relato direto de experiência do cooperado |

### 7.2 Ator afetado

| Código | Definição |
|---|---|
| `COOPERADO` | Pessoa associada que investe, acompanha ou resgata |
| `COOPERATIVA_SINGULAR` | Cooperativa que atende o cooperado e capta recursos |
| `SISTEMA_COOPERATIVO` | Estrutura central responsável por canais, APIs, dados e padrões |
| `MULTIPLOS` | Mais de um ator é afetado de forma relevante |
| `INDETERMINADO` | O relato não permite identificar o ator afetado |

A fonte do relato e o ator afetado são campos diferentes. Uma sugestão da cooperativa pode descrever uma dor do cooperado; um feedback do cooperado pode gerar custo operacional para a singular.

### 7.3 Etapa da jornada

| Código | Pergunta que o cooperado tenta responder |
|---|---|
| `DESCOBRIR` | “Quais produtos existem para mim?” |
| `ENTENDER` | “O que é este produto, qual é o risco, o prazo, a carência, o imposto e o custo?” |
| `COMPARAR_DECIDIR` | “Qual alternativa é melhor para meu objetivo e prazo?” |
| `APLICAR` | “Consigo investir o valor que tenho, sem erro e sabendo o que acontece depois?” |
| `ACOMPANHAR` | “Cadê meu dinheiro, quanto rendeu, quando vence e quando posso resgatar?” |
| `RESGATAR` | “Consigo retirar meu dinheiro quando preciso ou quando a regra permite?” |
| `HISTORICO_CONFERENCIA` | “Consigo conferir tudo o que aconteceu com meu investimento?” |
| `SUPORTE_RECLAMACAO` | “Quem resolve quando algo dá errado?” |
| `FORA_DA_JORNADA_ATUAL` | Pedido que não pertence à jornada atual de RDC, LCI e LCA |
| `INDETERMINADA` | Etapa não identificável com a evidência disponível |

### 7.4 Dor ou consequência

As dores devem ser descritas como consequência para o ator, não como solução desejada.

Exemplos de formulação adequada:

- não consegue concluir a aplicação;
- não consegue resgatar;
- não enxerga o investimento após aplicar;
- não sabe quanto receberia líquido;
- não entende risco, carência, vencimento ou custo;
- não consegue comparar alternativas;
- não consegue comprovar o histórico;
- perde confiança no canal ou na instituição;
- precisa buscar atendimento assistido;
- cooperativa absorve reclamação, retrabalho ou risco de conduta.

### 7.5 Mecanismo provável

| Código | Definição | Exemplos de sinais |
|---|---|---|
| `INFO_PRODUTO` | Informação de produto ausente, insuficiente ou incompreensível | Risco, custo, carência, liquidez e regras não explicados |
| `EXPOSICAO_DADO` | Dado existe na base, mas não é exposto ao canal | Líquido, IR, IOF, vencimento completo e fim de carência fora da API |
| `DATA_FRESHNESS_ESTADO` | Data freshness insuficiente — dado atrasado, ou seja, há muito tempo sem atualização — ou estado da operação não comunicado | Posição só no dia seguinte, aplicação invisível no fim de semana |
| `REGRA_ELEGIBILIDADE` | Regra de produto impede ou condiciona a ação | Carência, valor mínimo, janela operacional, liquidez restrita |
| `EXECUCAO_ERRO` | Falha na execução ou tratamento inadequado de erro | Erro genérico em aplicação ou resgate |
| `PERFORMANCE_DISPONIBILIDADE` | Lentidão ou indisponibilidade do serviço | Aplicativo lento em pico, aba indisponível |
| `UX_ENCONTRABILIDADE` | Dificuldade de encontrar, entender ou operar a interface | Botão de resgate não encontrado, falta de filtros |
| `DESENHO_ECONOMICO_PRATELEIRA` | Desenho de oferta, ticket, remuneração ou portfólio | Valor mínimo, ausência de Tesouro, LF ou fundos |
| `CONDUTA_CONFIANCA` | Transparência, adequação, promessa ou percepção de engano | Taxas percebidas como escondidas, recomendação sem suitability |
| `OPERACAO_ATENDIMENTO` | Processo operacional ou suporte não resolve a dor | Reclamação, retrabalho, dependência de agência |
| `INDETERMINADO` | Evidência insuficiente para atribuir mecanismo | Sintoma sem contexto causal |

Os mecanismos não são mutuamente exclusivos entre si quando há cadeia causal. Nesses casos, registra-se:

- **mecanismo primário:** aquele que passa no teste "se corrigíssemos só isso, a dor sumiria?";
- **mecanismo secundário:** aquele que amplifica, mascara ou prolonga a dor;
- **hipóteses alternativas:** mecanismos plausíveis que ainda não podem ser descartados.

### 7.6 Corroboração nos materiais

Cada interpretação deve indicar se há apoio em outros materiais do case:

| Nível | Significado |
|---|---|
| `CORROBORADO` | Outro material confirma diretamente o mecanismo ou a restrição |
| `COMPATIVEL` | Outro material é compatível, mas não prova a interpretação |
| `SEM_CORROBORACAO` | Nenhum material adicional sustenta a interpretação |
| `CONTRADITO` | Outro material enfraquece ou contradiz a interpretação |

Exemplo: a ausência de valor líquido nas APIs documentadas corrobora relatos de que o aplicativo só mostra rendimento bruto. Já a causa exata de um erro de resgate não é corroborada apenas pela existência de erro genérico na documentação.

---

## 8. Severidade, recorrência e confiança

Severidade, recorrência e confiança serão registradas separadamente. Nenhuma delas substitui as outras.

### 8.1 Severidade

A severidade mede a gravidade da consequência para o ator afetado, independentemente de quantas vezes o relato aparece.

| Nível | Critério orientador |
|---|---|
| `ALTA` | Bloqueia aplicação ou resgate, impede enxergar o dinheiro, gera risco de conduta/reclamação regulatória ou quebra forte de confiança |
| `MEDIA` | Dificulta decisão, acompanhamento ou planejamento, exige esforço adicional ou atendimento assistido |
| `BAIXA` | Inconveniência ou desejo de melhoria sem bloqueio relevante da tarefa |
| `INDETERMINADA` | Relato insuficiente para avaliar consequência |

A severidade deve ser justificada em texto. Um pedido de funcionalidade pode ter severidade baixa como pedido, mas revelar uma dor subjacente mais grave; nesse caso, pedido e dor são registrados separadamente.

### 8.2 Recorrência na amostra

A recorrência é apenas a contagem de itens semelhantes dentro do corpus analisado. Ela deve ser apresentada com denominador explícito, por exemplo “x de 26 feedbacks de cooperados”.

Recorrência na amostra **não** significa:

- percentual da base de cooperados afetada;
- frequência operacional do problema;
- impacto financeiro;
- prioridade automática.

Sem dados de volume, funil, erro, atendimento e captação, não é possível estimar prevalência.

### 8.3 Confiança da interpretação

| Nível | Critério |
|---|---|
| `ALTA` | Relato claro e mecanismo corroborado por outro material do case |
| `MEDIA` | Relato claro, mas mecanismo apenas compatível com os materiais |
| `BAIXA` | Relato ambíguo ou várias hipóteses igualmente plausíveis |
| `INDETERMINADA` | Evidência insuficiente para interpretar |

Confiança baixa não significa dor irrelevante. Significa apenas que a causa ainda não pode ser afirmada.

---

## 9. Relação com os objetivos da empresa

Para cada item, a relação com os objetivos será registrada apenas quando houver caminho causal defensável.

### 9.1 Campos de impacto

| Campo | Valores ou formato |
|---|---|
| Objetivo afetado | Guardrail, sucesso da jornada, NPS, captação, canal digital, operação da cooperativa |
| Direção | Prejudica, favorece, ambíguo ou indeterminado |
| Caminho causal | Frase curta explicando o mecanismo de impacto |
| Distância | Direto ou indireto |
| Horizonte | Imediato, trimestral ou estrutural |
| Confiança do impacto | Alta, média, baixa ou indeterminada |

### 9.2 Regras para evitar inflação de impacto

- Não marcar todos os objetivos por padrão;
- Distinguir efeito direto de efeito em cadeia;
- Não contar a mesma dor três vezes como se fossem três problemas independentes;
- Registrar efeitos negativos e trade-offs, não apenas benefícios esperados;
- Tratar captação como captação líquida e sustentável, não apenas volume bruto de aplicações;
- Tratar adoção digital como uso bem-sucedido e repetível, não apenas clique ou tentativa frustrada.

### 9.3 Exemplo de caminho causal

Relato: aplicação feita na sexta-feira e ainda invisível no domingo.

Leitura metodológica:

- **Guardrail/confiança:** prejudica diretamente, porque o cooperado não enxerga o próprio dinheiro;
- **Sucesso da jornada:** prejudica diretamente a etapa de acompanhar;
- **NPS:** prejudica diretamente a percepção da experiência;
- **Canal digital:** prejudica diretamente a disposição de confiar e reutilizar o canal;
- **Captação:** prejudica indiretamente, ao reduzir probabilidade de novas aplicações e aumentar chance de resgate ou migração.

O exemplo mostra por que a mesma dor pode afetar várias metas sem que isso signifique contagem tripla do problema.

---

## 10. Processo de aplicação

### Etapa 1 — Preparação do corpus

- Numerar os itens preservando a ordem original;
- Separar feedbacks de cooperados e sugestões de cooperativas;
- Transcrever literalmente cada item;
- Registrar fonte de cada item;
- Identificar itens compostos que exigem decomposição.

### Etapa 2 — Piloto do codebook

- Selecionar um subconjunto pequeno e diverso de itens;
- Aplicar o codebook;
- Registrar ambiguidades e casos de fronteira;
- Ajustar definições quando a ambiguidade for do instrumento, não do relato;
- Congelar a versão do codebook para a classificação completa ou registrar nova versão.

### Etapa 3 — Classificação item a item

Para cada item:

1. Identificar natureza da evidência;
2. Identificar ator afetado;
3. Identificar etapa da jornada;
4. Formular a dor como consequência;
5. Atribuir mecanismo primário, secundário e hipóteses alternativas;
6. Aplicar o teste "se corrigíssemos só isso, a dor sumiria?";
7. Verificar corroboração em APIs, tabelas, enunciado e backlog;
8. Avaliar severidade e confiança;
9. Relacionar com objetivos e guardrails por caminho causal;
10. Registrar evidência faltante.

### Etapa 4 — Revisão de consistência

- Relêem-se itens com códigos semelhantes para verificar uso consistente das categorias;
- Revisam-se itens ambíguos e residuais;
- Verifica-se se algum pedido foi tratado como dor sem justificativa;
- Verifica-se se algum sintoma foi tratado como causa;
- Verifica-se se impactos em metas têm caminho causal explícito.

### Etapa 5 — Síntese por mecanismo e cadeia causal

Os itens são agrupados por mecanismo e relação causal, não apenas por palavras semelhantes. A síntese deve mostrar:

- quais mecanismos concentram dores severas;
- quais mecanismos são corroborados pelos materiais técnicos;
- onde cooperados e cooperativas convergem;
- onde há pedidos de prateleira que não atacam a dor atual;
- quais hipóteses continuam fracas ou indeterminadas.

### Etapa 6 — Formulação do problema raiz

O problema raiz candidato deve:

- explicar vários sintomas;
- apontar um mecanismo causal;
- ser falsificável por evidência adicional;
- indicar onde intervir;
- respeitar restrições e guardrails;
- não ser apenas uma solução disfarçada.

### Etapa 7 — Teste de sensibilidade

Antes de fechar a análise, deve-se verificar:

- a conclusão se mantém se itens ambíguos forem removidos?
- a conclusão se mantém se pedidos de prateleira forem excluídos da contagem de dores?
- a conclusão depende de uma única interpretação frágil?
- há uma explicação alternativa igualmente compatível com os materiais?

---

## 11. Regras de decisão para casos ambíguos

1. **Pedido não é dor.** Um pedido só é ligado a uma dor quando o relato ou outro material sustenta essa ligação.
2. **Sintoma não é causa.** Erro, lentidão e invisibilidade são manifestações; a causa precisa ser inferida com cautela.
3. **Emoção é evidência de percepção, não prova técnica.** “Fui enganado” prova quebra de confiança percebida, não prova cobrança indevida.
4. **Comparação não detalha mecanismo.** “Copiem o aplicativo do Sicoob” indica insatisfação comparativa, mas não diz qual capacidade falta.
5. **Termo errado também é dado.** Uso de “CDB” por cooperado pode indicar confusão de produto ou nomenclatura.
6. **Cooperativa não fala automaticamente pelo cooperado.** É preciso distinguir observação da ponta, interesse operacional e desejo de prateleira.
7. **Dado existente não é dado acessível.** Se a tabela guarda a informação, mas a API não expõe, o mecanismo pode ser exposição de dado, não ausência de dado.
8. **Regra legítima pode gerar dor por má comunicação.** Carência e liquidação podem estar corretas e, ainda assim, produzir sensação de dinheiro preso se forem invisíveis.
9. **Cache não é sinônimo de data freshness.** Performance e data freshness — há quanto tempo o dado foi atualizado, medido pela idade/defasagem do dado (data age/lag) — são dimensões diferentes.
10. **Na dúvida, registrar alternativas.** A análise ganha credibilidade ao mostrar o que não sabe.

---

## 12. Exemplos de fronteira

Os exemplos abaixo servem para calibrar o codebook. Eles não substituem a classificação completa do corpus.

### Exemplo A — Aplicação invisível no fim de semana

**Relato:** “Apliquei o dinheiro na sexta, hoje é domingo e ainda não aparece”

- **Natureza:** observação e sintoma;
- **Ator:** cooperado;
- **Jornada:** acompanhar;
- **Dor:** não enxerga o investimento após aplicar;
- **Mecanismo primário provável:** data freshness e estado da operação;
- **Mecanismo secundário:** comunicação insuficiente sobre liquidação e visibilidade;
- **Corroboração:** compatível com liquidação até as 17h e carga de saldo em D1;
- **Severidade:** alta, por invisibilidade do dinheiro e quebra de confiança;
- **Confiança:** média a alta quanto à família do mecanismo; menor quanto à causa exata;
- **Evidência faltante:** horário da aplicação, estado da operação, regra de visibilidade em fim de semana e existência de falha técnica.

### Exemplo B — Dinheiro percebido como preso

**Relato:** “Meu dinheiro fica parado para sempre e não consigo retirar”

- **Natureza:** sintoma e percepção;
- **Ator:** cooperado;
- **Jornada:** resgatar;
- **Dor:** não consegue acessar o dinheiro e não entende o motivo;
- **Mecanismo:** indeterminado entre regra de elegibilidade/carência, execução/erro, informação de produto e encontrabilidade;
- **Corroboração:** APIs documentam erro genérico e tabelas contêm fim de carência não exposto, mas isso não prova a causa deste caso;
- **Severidade:** alta;
- **Confiança:** baixa quanto ao mecanismo;
- **Evidência faltante:** produto, data de aplicação, carência, tentativa de resgate, mensagem recebida e regra aplicável.

Este exemplo mostra por que severidade alta e confiança baixa podem coexistir.

### Exemplo C — Pedido de Tesouro Direto

**Relato:** “Disponibilizar Tesouro Direto”

- **Natureza:** pedido de prateleira;
- **Ator:** cooperativa como fonte; cooperado como possível beneficiário indireto;
- **Jornada:** fora da jornada atual de RDC, LCI e LCA;
- **Dor:** não evidenciada diretamente pelo item;
- **Mecanismo:** desenho de prateleira;
- **Relação com objetivos:** hipótese de captação ou retenção, a ser demonstrada; não corrige, por si só, erro, atraso ou falta de informação nos produtos atuais;
- **Evidência faltante:** demanda dos cooperados, canibalização da captação da singular, custo operacional, suitability e impacto em liquidez.

### Exemplo D — Rendimento apenas bruto

**Relato:** “O aplicativo não me mostra o rendimento líquido, só o bruto.”

- **Natureza:** observação;
- **Ator:** cooperado;
- **Jornada:** acompanhar e planejar;
- **Dor:** não sabe quanto efetivamente ganhou ou receberia;
- **Mecanismo primário provável:** exposição de dado e informação de produto;
- **Corroboração:** tabela `POSICAO` contém IR, IOF e valor líquido; APIs documentadas expõem valor bruto;
- **Severidade:** média a alta, conforme impacto no planejamento e na confiança;
- **Confiança:** alta quanto à lacuna de exposição;
- **Evidência faltante:** regra de cálculo do líquido exibido, data-base e tratamento de estimativa versus valor realizado.

---

## 13. Síntese: da classificação ao problema raiz

A classificação não termina em contagens. A síntese deve construir cadeias causais no formato:

```text
condição do sistema
→ mecanismo
→ falha ou atrito na jornada
→ dor do cooperado ou da cooperativa
→ consequência para guardrails e objetivos
```

Exemplo de estrutura, ainda como hipótese a testar:

```text
dado relevante existe na base, mas não é exposto com data freshness e estado claros
→ cooperado não entende produto, saldo líquido, carência e previsão de visibilidade
→ aplicação e resgate geram incerteza, erro percebido e sensação de dinheiro preso
→ confiança e NPS caem, canal digital é evitado e captação futura é prejudicada
```

Uma hipótese desse tipo só poderá ser promovida a problema raiz se a classificação completa mostrar convergência de evidências, corroboração técnica e resistência ao teste de sensibilidade.

Também devem ser explicitadas hipóteses concorrentes. Por exemplo, performance em horários de pico pode constituir um segundo mecanismo relevante, e valor mínimo pode constituir barreira econômica distinta. O trabalho de produto não exige fingir que existe uma única causa para tudo; exige escolher onde intervir primeiro, com critérios e trade-offs claros.

---

## 14. Controles de qualidade

Para reduzir viés e aumentar confiabilidade:

- **Codebook prévio:** categorias definidas antes da classificação completa;
- **Piloto:** teste do instrumento em subconjunto diverso;
- **Preservação literal:** citação original sempre visível;
- **Separação fato/inferência:** campos distintos para relato, código e interpretação;
- **Categoria residual:** itens ambíguos não são forçados;
- **Hipóteses alternativas:** registradas quando plausíveis;
- **Corroboração técnica:** confronto com APIs, tabelas e backlog;
- **Revisão de consistência:** itens semelhantes devem receber tratamento semelhante;
- **Teste de sensibilidade:** conclusões devem resistir à remoção de itens frágeis;
- **Registro de mudanças:** alterações no codebook são versionadas;
- **Limitações explícitas:** ausência de denominador e de métricas operacionais é declarada.

Quando houver mais de um analista, recomenda-se classificação independente de uma amostra e discussão das divergências. Divergência não é erro automático; ela frequentemente revela categoria mal definida ou evidência insuficiente.

---

## 15. Limitações

Esta metodologia trabalha com os materiais disponíveis no case. Suas principais limitações são:

1. **Amostra qualitativa pequena:** 26 feedbacks e 11 sugestões não permitem estimar prevalência.
2. **Ausência de denominador:** não se sabe quantos cooperados investem, tentam investir ou resgatar.
3. **Ausência de métricas operacionais:** não há taxas de erro, latência, disponibilidade, funil, abandono ou contatos de suporte.
4. **Ausência de segmentação:** não há recorte por cooperativa, perfil, saldo, produto, canal ou familiaridade digital.
5. **Causas técnicas não observadas diretamente:** APIs e tabelas indicam possibilidades, mas não provam a causa de cada relato.
6. **Metas sem linha de base:** NPS atual, captação atual e uso digital atual não foram fornecidos.
7. **Backlog sem estimativas detalhadas:** esforço, dependências e risco de cada demanda não estão quantificados.
8. **Ponto de auditoria sem prazo explicitado:** sua urgência e consequência precisam ser tratadas como restrição a confirmar.

Essas limitações não invalidam a análise. Elas definem o grau de certeza que a análise pode reivindicar e apontam quais evidências deveriam ser buscadas em um cenário real.

---

## 16. Estrutura de registro de cada item

Cada item classificado deve conter, no mínimo:

| Campo | Descrição |
|---|---|
| ID | Identificador estável do item |
| Corpus | Cooperados ou cooperativas |
| Citação original | Texto literal do relato |
| Natureza da evidência | Primária e secundária, se houver |
| Fonte | Quem relatou |
| Ator afetado | Quem sofre a consequência |
| Etapa da jornada | Onde a tarefa quebra |
| Dor/consequência | Efeito observável para o ator |
| Mecanismo primário | Mecanismo que passa no teste "se corrigíssemos só isso, a dor sumiria?" |
| Mecanismo secundário | Mecanismo que amplifica ou mascara a dor |
| Hipóteses alternativas | Explicações plausíveis não descartadas |
| Corroboração | Relação com APIs, tabelas, enunciado e backlog |
| Severidade | Alta, média, baixa ou indeterminada, com justificativa |
| Confiança | Alta, média, baixa ou indeterminada |
| Impacto em guardrails | Direção e caminho causal |
| Impacto em NPS | Direção, distância, horizonte e caminho causal |
| Impacto em captação | Direção, distância, horizonte e caminho causal |
| Impacto em canal digital | Direção, distância, horizonte e caminho causal |
| Impacto operacional | Efeito para cooperativa e atendimento |
| Evidência faltante | O que seria necessário para confirmar a interpretação |
| Observações | Fronteiras, ambiguidades e decisões do analista |

---

## 17. Produtos esperados da análise

Ao aplicar esta metodologia, o documento de análise deverá entregar:

1. Classificação completa dos 26 feedbacks de cooperados;
2. Classificação completa das 11 sugestões de cooperativas;
3. Síntese por etapa da jornada;
4. Síntese por mecanismo primário;
5. Comparação entre cooperados e cooperativas;
6. Dores principais de cada ator;
7. Hipóteses de problema raiz e hipóteses concorrentes;
8. Relação das dores com guardrails e metas;
9. Restrições técnicas e operacionais corroboradas;
10. Evidências faltantes e como seriam obtidas em cenário real;
11. Base para geração de soluções candidatas e critérios de priorização;
12. Insumos para trade-off e ordenação do backlog.

A análise não deve pular diretamente da contagem de categorias para a solução. Entre classificação e priorização, ainda são necessárias análise de restrições, geração de alternativas, critérios de decisão, validação e avaliação de risco.

---

## 18. Registro de decisões metodológicas

| Data | Decisão | Justificativa |
|---|---|---|
| 14/12/2026 | Classificar por dimensões independentes, sem gaveta única | Um feedback pode envolver jornada, dor, mecanismo, risco e múltiplas metas |
| 14/12/2026 | Separar feedbacks de cooperados e sugestões de cooperativas | Atores e naturezas de evidência diferentes não devem ser somados |
| 14/12/2026 | Distinguir sintoma, dor, mecanismo e pedido | Evitar confundir manifestação, consequência, causa e solução desejada |
| 14/12/2026 | Usar teste "se corrigíssemos só isso, a dor sumiria?" para mecanismo primário | Identificar o ponto de intervenção que realmente reduziria a dor |
| 14/12/2026 | Adotar hierarquia guardrails → jornada → NPS → captação/digital | Evitar perseguir metas de negócio sacrificando confiança e conduta |
| 14/12/2026 | Separar severidade, recorrência e confiança | Gravidade, contagem na amostra e força da inferência são dimensões distintas |
| 14/12/2026 | Não criar escore composto com notas arbitrárias | Evitar precisão enganosa em corpus qualitativo sem denominador |
| 14/12/2026 | Permitir categoria residual e hipóteses alternativas | Não forçar interpretação quando a evidência é insuficiente |
| 14/12/2026 | Relacionar metas por caminho causal | Impedir inflação de impacto e contagem múltipla do mesmo problema |
| 14/12/2026 | Incorporar apenas frameworks complementares que auxiliem uma decisão concreta | Manter a metodologia objetiva e orientada à solução |

---

## 19. Frameworks complementares de design thinking e produto

Esta metodologia não adota frameworks apenas por serem conhecidos. Cada framework complementar foi incluído porque auxilia uma decisão específica do case: compreender o problema, classificar evidências, sintetizar mecanismos, formular o problema raiz ou preparar a priorização.

A lógica central continua sendo a definida nas seções anteriores: evidência antes de interpretação, dimensões independentes, separação entre sintoma, dor, mecanismo e pedido, teste "se corrigíssemos só isso, a dor sumiria?", guardrails primeiro e relação com metas por caminho causal. Os frameworks abaixo **apoiam** essa lógica; eles não a substituem.

### 19.1 Mapa de uso dos frameworks adotados

| Framework | Etapa em que auxilia | Decisão que ajuda a tomar | Como será usado neste case | Limite que deve ser respeitado |
|---|---|---|---|---|
| **Double Diamond** | Macroprocesso | Separar entendimento do problema e geração de solução | Organizar o trabalho em dois movimentos: primeiro divergir e convergir no problema; depois divergir e convergir na solução | Não classifica feedbacks sozinho; é estrutura de processo, não evidência |
| **Análise temática** | Classificação | Transformar relatos qualitativos em temas e mecanismos defensáveis | Codificar itens com codebook, revisar categorias, preservar citações e produzir síntese analítica | Não estima prevalência sem denominador |
| **Diagrama de afinidade** | Síntese | Agrupar itens por afinidade de dor e mecanismo | Agrupar depois da codificação, por mecanismo e consequência, não apenas por palavras semelhantes | Afinidade visual não prova causalidade |
| **Jobs To Be Done** | Interpretação da necessidade | Distinguir pedido de funcionalidade e progresso que o cooperado tenta realizar | Traduzir pedidos como simulador, alertas e histórico em tarefas e resultados esperados | Necessidade inferida deve ser marcada como inferência |
| **Mapa de jornada** | Localização da dor | Identificar em qual etapa a experiência quebra | Posicionar dores em descobrir, entender, comparar, aplicar, acompanhar, resgatar e conferir histórico | Jornada idealizada não substitui evidência dos relatos |
| **Service blueprint** | Ligação experiência–operação | Conectar o que o cooperado vê com APIs, dados, regras e operação | Relacionar tela e canal digital com back-end, carga de dados, liquidação, carência, tabelas e atendimento da cooperativa | Não prova causa técnica de cada relato sem logs e métricas |
| **Árvore de problemas** | Formulação causal | Separar causas, problema central e efeitos | Organizar mecanismos, problema raiz candidato, hipóteses concorrentes e consequências para metas | Árvore é hipótese estruturada, não prova causal definitiva |
| **Opportunity Solution Tree** | Transição para solução | Ligar resultado, oportunidades, soluções candidatas e experimentos | Transformar dores agrupadas em oportunidades antes de gerar e priorizar soluções | Não deve ser usada para forçar solução antes do diagnóstico |
| **Impact Mapping** | Priorização e trade-off | Ligar objetivo, atores, impactos esperados e entregas | Justificar backlog por mudança de comportamento e caminho causal até as metas | Impacto esperado precisa ser validado; não é benefício garantido |

### 19.2 Double Diamond como macroprocesso

O Double Diamond será usado apenas como estrutura geral do trabalho:

1. **Descobrir:** estudar o contexto, ler os materiais e abrir o problema;
2. **Definir:** classificar evidências, sintetizar mecanismos e formular o problema raiz;
3. **Desenvolver:** gerar soluções candidatas e analisar restrições;
4. **Entregar:** priorizar uma solução, definir validação, épicos, histórias e trade-off.

Sua utilidade é impedir a inversão metodológica de escolher uma solução e depois procurar feedbacks que a justifiquem.

### 19.3 Análise temática e diagrama de afinidade na classificação

A análise temática é a base qualitativa da classificação. Ela sustenta o uso de codebook, piloto, revisão de categorias, categoria residual e narrativa analítica rastreável até as citações originais.

O diagrama de afinidade entra depois da codificação inicial, como técnica de síntese. Neste case, a afinidade relevante não é semelhança de vocabulário, e sim semelhança de:

- etapa da jornada;
- dor ou consequência;
- mecanismo provável;
- risco para guardrails;
- caminho causal até os objetivos.

Assim, relatos com frases diferentes podem pertencer ao mesmo agrupamento se apontarem para o mesmo mecanismo. Inversamente, relatos com palavras parecidas devem permanecer separados se tiverem causas prováveis distintas.

### 19.4 Jobs To Be Done para separar pedido e necessidade

Muitos feedbacks são formulados como pedidos: simulação, filtros, alertas, histórico, agendamento, resgate automático ou novos produtos. O Jobs To Be Done ajuda a perguntar qual progresso o ator tenta realizar.

A pergunta orientadora é:

> Quando o cooperado pede esta funcionalidade ou produto, que tarefa ele está tentando concluir, em qual situação e com qual critério de sucesso?

Essa tradução evita dois erros opostos: aceitar todo pedido como requisito e descartar todo pedido como irrelevante. O pedido é evidência; a necessidade subjacente é interpretação e deve ser registrada com nível de confiança.

### 19.5 Mapa de jornada e service blueprint

O mapa de jornada localiza a dor na experiência do cooperado. O service blueprint amplia essa leitura para a operação completa:

- **Frontstage:** aplicativo, internet banking, mensagens, telas, notificações e atendimento visível;
- **Backstage:** APIs, regras de negócio, carga de dados, liquidação, tabelas, controles, auditoria e processos da cooperativa;
- **Evidências:** posição exibida, histórico, extrato, mensagem de erro, alerta, comprovante e reclamação.

Esse framework é especialmente aderente ao case porque o papel de Product Owner foi definido com foco em serviços, APIs e infraestrutura de back-end. Ele ajuda a demonstrar que uma dor percebida na interface pode ter origem em contrato de API, data freshness, regra de elegibilidade, estado da operação ou comunicação insuficiente.

### 19.6 Árvore de problemas para causalidade

Depois da classificação e da síntese por afinidade, a árvore de problemas organiza:

- causas e condições do sistema;
- mecanismos intermediários;
- problema central candidato;
- efeitos para cooperado, cooperativa, guardrails e metas.

Diagramas de Ishikawa e perguntas sucessivas de “por quê” podem apoiar a exploração de causas, mas não serão tratados como prova isolada. Em sistemas digitais financeiros, causas costumam interagir; portanto, hipóteses concorrentes e mecanismos secundários devem permanecer visíveis.

### 19.7 Opportunity Solution Tree e Impact Mapping depois do diagnóstico

A Opportunity Solution Tree e o Impact Mapping não serão usados para classificar feedback bruto. Eles entram depois que dores e mecanismos estiverem sintetizados.

- A **Opportunity Solution Tree** ajuda a ligar resultado desejado, oportunidades, soluções candidatas e experimentos de validação;
- O **Impact Mapping** ajuda a ligar objetivo, atores, impactos comportamentais esperados e entregas do backlog.

Juntos, eles preparam a escolha de uma única solução priorizada e o trade-off trimestral sem transformar a lista de pedidos em backlog automático.

### 19.8 Sequência integrada de uso

A sequência adotada será:

```text
Double Diamond
→ análise temática com codebook
→ Jobs To Be Done e mapa de jornada
→ service blueprint
→ diagrama de afinidade por dor e mecanismo
→ árvore de problemas
→ Opportunity Solution Tree
→ Impact Mapping
→ priorização, validação e trade-off
```

Essa sequência preserva a ordem lógica do trabalho: primeiro compreender e classificar, depois sintetizar causalidade, só então gerar soluções, priorizar e definir como validar.

---

## Conclusão metodológica

A qualidade da solução priorizada dependerá da qualidade do diagnóstico. Por isso, esta metodologia trata feedback como evidência a ser interpretada com disciplina, e não como voto em uma funcionalidade.

O objetivo final da classificação é permitir uma afirmação defensável no seguinte formato:

> Com base nos relatos, nas APIs, nas tabelas e no backlog disponíveis, o problema mais relevante não é apenas a soma de reclamações isoladas. Há um mecanismo identificável que produz dores recorrentes na jornada, afeta guardrails e metas por caminhos causais explícitos e pode ser atacado dentro das restrições do trimestre, com trade-offs conhecidos e validação mensurável.

Somente depois dessa etapa faz sentido propor soluções, escolher uma única solução priorizada e ordenar o backlog.
