# Briefing do problema — Case Sicoob

> **Antes de ler:** Este documento resume o enunciado do case: quem pede, o que se espera e quais materiais existem. É o ponto de partida para entender o restante do repositório. Termos técnicos estão explicados no [glossário](../entrega/glossario.md).

**Vaga:** Analista de Produtos Sênior (Investimentos), Sicoob, código 187549
**Papel assumido no case:** Product Owner de investimentos (termo do enunciado)
**Sistema fictício do case:** SISCOOP TOP BRASIL
**Produto em foco:** renda fixa — RDC, LCI e LCA
**Prazo de entrega informado:** 18/12/2026
**Data deste briefing:** 14/12/2026

> **Natureza deste documento:** este é um briefing do problema, feito **antes** da classificação dos feedbacks. Ele organiza o que o enunciado afirma, o que os materiais mostram, o que ainda é hipótese e o que falta saber. Ele **não** classifica os 26 feedbacks, **não** define ainda o problema raiz, **não** escolhe uma solução e **não** ordena o backlog. Essas decisões vêm nas etapas seguintes, com o raciocínio explícito.

---

## 1. Resumo executivo do problema

O SISCOOP TOP BRASIL é um sistema cooperativo tradicional em processo de modernização dos canais digitais — internet banking e mobile. A área de produtos de investimentos precisa fazer com que a jornada de investir seja fluida e eficiente para os cooperados, sustentada por serviços, APIs e infraestrutura de back-end que também atendam às necessidades das cooperativas singulares.

O sinal de alerta é claro: no último trimestre, uma pesquisa de NPS mostrou que a experiência dos cooperados com **renda fixa** é menos satisfatória do que com **renda variável**. O próprio enunciado resume as reclamações em três frentes:

1. **Informações insuficientes** sobre os produtos de renda fixa (RDC, LCI e LCA);
2. **Demora na atualização** das informações de investimentos;
3. **Erros ao realizar movimentações**.

Ao mesmo tempo, o enunciado reconhece fragilidades técnicas: **baixa performance em alguns endpoints de renda fixa** e **informações indisponíveis na estrutura atual**.

O desafio do Product Owner, portanto, não é apenas “melhorar o aplicativo”. É entender onde a jornada quebra — na informação, no dado, na regra de negócio, na performance ou na comunicação do estado da operação — e priorizar **uma única solução** que ataque o problema raiz, dentro de um trimestre já ocupado por outras demandas, sem perder de vista três metas simultâneas e um ponto de auditoria externa.

Em uma frase: **cooperados não conseguem investir, acompanhar e resgatar renda fixa pelos canais digitais com informação suficiente, atualizada e confiável — e ainda não sabemos, com os materiais disponíveis, quanto disso é falta de dado, quanto é dado que existe mas não é exposto, quanto é regra de produto mal comunicada e quanto é falha técnica.**

Essa última parte é justamente o trabalho de análise. Este briefing separa o que já é fato do que ainda precisa ser provado.

---

## 2. Contexto: quem é quem neste problema

### 2.1 O sistema cooperativo fictício

O SISCOOP TOP BRASIL **não é o Sicoob real**. É um sistema cooperativo fictício, criado para o case, com características de um sistema tradicional em modernização digital. Toda análise deve tratar os dados do case como dados desse sistema fictício. Referências ao Sicoob real servem apenas como contexto de mercado e de cooperativismo, nunca como evidência sobre o SISCOOP TOP BRASIL.

### 2.2 Os atores envolvidos

| Ator | Papel no problema | O que está em jogo para ele |
|---|---|---|
| **Cooperado** | Dono e usuário da cooperativa; investe, acompanha e resgata pelos canais digitais | Entender o produto, ver seu dinheiro, movimentar sem erro e confiar no canal |
| **Cooperativa singular** | Atende diretamente o cooperado; capta recursos via RDC, LCI e LCA; responde localmente pelo relacionamento | Captação, satisfação do cooperado, reclamações, custo de atendimento e risco de conduta |
| **Sistema/centro cooperativo** | Provê tecnologia, canais, APIs, back-end e padrões para as singulares | Escala, performance, consistência de dados e evolução da plataforma |
| **Time de produtos de investimentos** | Define a evolução da experiência e prioriza o backlog | Entregar as metas do ano com capacidade limitada de um trimestre |
| **Product Owner de investimentos** | Papel assumido no case; garante que serviços, APIs e back-end sustentem a jornada | Diagnosticar o problema raiz, priorizar uma solução e defender trade-offs |
| **Auditoria externa** | Apontou ponto a resolver no controle de margem de renda variável | Conformidade; é uma demanda do planejamento que não pode ser tratada como opcional sem justificativa |
| **Banco Central (BACEN)** | Supervisor das cooperativas; recebe reclamações de cooperados | Uma reclamação já foi registrada porque o cooperado não visualizou o investimento no dia da aplicação; reclamação no BACEN é sinal de risco de conduta e de confiança |

### 2.3 Por que o back-end é parte central do problema

O enunciado é explícito: o back-end “disponibiliza os dados de investimentos para os canais digitais e define regras de negócios para compra, resgate e acompanhamento”. Ou seja, a experiência que o cooperado vê no aplicativo é consequência direta de:

- quais dados as APIs expõem;
- qual é o data freshness desses dados — há quanto tempo foram atualizados;
- quais regras de elegibilidade, carência, liquidez e liquidação são aplicadas;
- como erros são tratados e comunicados;
- qual é a performance dos endpoints nos horários de uso real.

Por isso, uma leitura apenas de interface seria insuficiente. O problema pode estar na tela, mas também pode estar no contrato da API, na carga de dados, na regra de negócio ou na ausência de um estado intermediário bem comunicado — por exemplo, “aplicação recebida, liquidação até as 17h, posição visível a partir de X”.

---

## 3. Os produtos em foco, em linguagem simples

O escopo de renda fixa do case é **RDC, LCI e LCA**. A explicação completa dos produtos está em [`contexto-case.md`](contexto-case.md). Aqui vai apenas o mínimo para ler este briefing sem tropeçar nos termos.

- **Renda fixa** é, em essência, emprestar dinheiro a uma instituição e receber de volta com juros, segundo regras conhecidas na contratação. Não significa risco zero nem liquidez imediata garantida.
- **RDC — Recibo de Depósito Cooperativo:** depósito a prazo emitido pela cooperativa. É o equivalente funcional do CDB bancário, mas emitido por cooperativa de crédito. Pode ter liquidez diária, carência ou vencimento fechado, conforme a modalidade contratada. O rendimento sofre Imposto de Renda regressivo sobre o ganho, e IOF pode incidir em resgates muito precoces.
- **LCI — Letra de Crédito Imobiliário:** título emitido pela instituição financeira com lastro em créditos imobiliários. Para pessoa física, o rendimento tinha isenção de Imposto de Renda nas regras consideradas neste case. Tem prazo mínimo/carência; antes disso, em regra, não há resgate.
- **LCA — Letra de Crédito do Agronegócio:** título emitido pela instituição financeira com lastro em créditos do agronegócio. Também tinha isenção de Imposto de Renda para pessoa física nas regras consideradas e também tem prazo mínimo/carência.
- **Carência** é o período inicial em que o resgate não é permitido. **Vencimento** é a data final do título. **Liquidez** é a facilidade de transformar o investimento em dinheiro disponível. São três coisas diferentes, e confundir as três gera exatamente o tipo de frustração relatado nos feedbacks.
- **Valor bruto** é o valor antes de impostos e custos. **Valor líquido** é o que efetivamente importa para o planejamento do cooperado, depois de IR, IOF e eventuais custos.
- **Captação** é o dinheiro que a cooperativa recebe dos cooperados por meio desses produtos e usa para financiar sua operação e o crédito aos associados. Para a singular, RDC, LCI e LCA não são só “produtos do aplicativo”: são fonte de funding.

Produtos citados pelas cooperativas, mas **fora do escopo direto** de renda fixa do case, incluem Tesouro Direto, Letra Financeira (LF) e novos fundos. Eles aparecem como pedidos de ampliação de prateleira e precisam ser avaliados com cuidado: ampliar prateleira não corrige, por si só, erro de movimentação, atraso de atualização ou falta de informação nos produtos atuais.

---

## 4. As três metas do ano — e a tensão entre elas

O enunciado define três metas simultâneas:

| Meta | Valor | O que ela exige |
|---|---|---|
| Experiência digital | **NPS 90** | Quase ausência de detratores; experiência percebida como excelente e recomendável |
| Captação de renda fixa | **+10%** | Mais aplicações líquidas em RDC, LCI e LCA |
| Uso de canais digitais | **+25%** | Mais cooperados investindo e acompanhando pelo digital, em vez de agência ou atendimento assistido |

### 4.1 O que significa NPS 90

NPS é Net Promoter Score. Ele nasce da pergunta “de 0 a 10, quanto você recomendaria?”. Respostas 9–10 são promotores; 7–8, neutros; 0–6, detratores. O NPS é o percentual de promotores menos o percentual de detratores, variando de −100 a +100.

Um NPS de **90** é uma meta extremamente alta. Na prática, ela exige uma base quase só de promotores e praticamente nenhum detrator. Isso importa para o case porque qualquer dor recorrente — erro ao resgatar, dinheiro que não aparece, informação que falta — gera detratores e torna a meta aritmeticamente muito difícil. Não basta “melhorar um pouco”: é preciso eliminar as causas estruturais de insatisfação.

### 4.2 As tensões que o PO precisa enxergar

- **NPS × captação:** empurrar captação sem corrigir informação, erro e atraso pode aumentar o volume de cooperados frustrados e derrubar o NPS.
- **Captação × canal digital:** se o canal digital falha, o cooperado volta para a agência ou desiste; a captação pode até acontecer, mas não pela jornada digital que a meta quer ampliar.
- **Canal digital × confiança:** ampliar uso digital em 25% exige que o cooperado confie no que vê. Dado desatualizado, saldo que some no fim de semana e erro genérico corroem exatamente essa confiança.
- **Prateleira × foco:** pedidos como Tesouro Direto, LF e novos fundos podem parecer caminho para captação, mas competem pela mesma capacidade do trimestre e podem desviar o foco da dor atual em RDC, LCI e LCA.
- **Velocidade × data freshness:** cache pode melhorar performance, mas, se o dado já nasce atrasado em D1, acelerar a entrega de dado velho pode piorar a percepção de desatualização.

Essas tensões não são um detalhe de apresentação. Elas são o critério pelo qual a solução priorizada e o trade-off do backlog serão julgados.

---

## 5. A jornada do cooperado que está quebrando

Para ler os feedbacks sem classificá-los ainda, ajuda enxergar a jornada completa que o cooperado tenta percorrer. Cada etapa tem uma pergunta que ele precisa responder sozinho, no canal digital:

1. **Descobrir e entender:** “O que é RDC, LCI e LCA? Qual é o risco, o prazo, a carência, o imposto e o custo de cada um?”
2. **Comparar e decidir:** “Qual produto rende mais para o meu prazo e objetivo? Quanto recebo líquido? Como se compara ao CDI?”
3. **Aplicar:** “Consigo investir o valor que tenho, sem erro, entendendo quando o dinheiro sai da conta e quando aparece investido?”
4. **Acompanhar:** “Cadê meu dinheiro? Quanto rendeu, bruto e líquido? Quando vence? Quando posso resgatar?”
5. **Resgatar:** “Consigo tirar meu dinheiro quando preciso ou quando a regra permite, sem erro e sabendo quanto cai e quando?”
6. **Conferir o histórico:** “Consigo provar para mim mesmo tudo o que aconteceu com meu investimento?”

O enunciado e os materiais indicam atrito em todas essas etapas, mas com pesos ainda desconhecidos. A classificação dos feedbacks vai dizer onde a dor se concentra; este briefing apenas registra que o problema não está confinado a uma única tela ou a um único momento.

Há ainda uma etapa invisível para o cooperado, mas decisiva: **a liquidação e a atualização da posição**. As APIs documentadas informam liquidação até as 17 horas, e a carga de saldo atual é em D1 — ou seja, o dado de hoje só aparece na base amanhã. Quando essa mecânica não é comunicada, o cooperado interpreta o intervalo como desaparecimento do dinheiro.

---

## 6. O que os materiais mostram — inventário de evidências

Esta seção inventaria as evidências disponíveis **sem classificá-las**. A classificação é a próxima etapa e deve ser feita item a item, separando sintoma, dor, causa possível, pedido explícito e evidência que falta.

### 6.1 Feedbacks dos cooperados: 26 relatos

O arquivo de cooperados traz **26 feedbacks**. Em linguagem direta, os relatos falam de:

- desejo de simular o impacto de resgatar antes do prazo;
- falta de filtros para acompanhar investimentos;
- erro toda vez que tenta resgatar;
- falta de alertas de vencimento;
- processo de investir confuso, demorado e sem informações;
- sensação de dinheiro parado para sempre, sem conseguir retirar;
- valor mínimo considerado alto e percepção de que só existe opção de investir R$ 1.000;
- pergunta literal: “Cade meu dinheiro”;
- dificuldade para encontrar o botão de resgate;
- impossibilidade de ver o histórico completo das movimentações, gerando insegurança;
- falta de informação sobre risco de cada investimento;
- não conseguir tirar o salário de um “CDB 2029”;
- pedido para copiar o aplicativo do Sicoob, percebido como melhor;
- impossibilidade de movimentar o dinheiro;
- lentidão do aplicativo de manhã e no fim da tarde, impedindo consulta;
- dificuldade para acompanhar o rendimento e atualizações que não são em tempo real;
- aplicação feita na sexta-feira e ainda invisível no domingo;
- erro em toda tentativa de aplicação;
- atualização somente no dia seguinte à aplicação;
- exibição apenas do rendimento bruto, sem o líquido;
- dificuldade para comparar produtos de renda fixa;
- saber apenas o ano de vencimento da LCA;
- sensação de ter sido enganado por taxas escondidas;
- desconhecimento dos custos de cada investimento;
- falta de explicações claras sobre cada produto.

**Limite desta evidência:** são 26 relatos qualitativos, sem denominador. Eles provam que as dores existem, mas não dizem quantos cooperados são afetados, com que frequência, em quais cooperativas, em quais horários ou com qual impacto em captação e NPS. Qualquer conclusão sobre prevalência exigiria dados que o case não fornece — e declarar essa limitação faz parte de um bom raciocínio de produto.

### 6.2 Sugestões das cooperativas: 11 itens

O arquivo de cooperativas traz **11 sugestões**. Elas misturam dores observadas na ponta, pedidos de funcionalidade e pedidos de prateleira:

1. Faltam recomendações de produtos de investimento;
2. Rentabilidade percentual dos investimentos;
3. Disponibilizar Tesouro Direto;
4. Cooperado abriu reclamação no BACEN porque não visualizou o investimento no dia em que investiu;
5. Disponibilização de LF;
6. Evoluir o aplicativo para mostrar histórico de resgates;
7. Funcionalidade de agendamento de movimentações;
8. A aba de investimentos não funciona nos horários de pico;
9. Funcionalidade de resgate automático;
10. Comparar a rentabilidade com o CDI;
11. Liberação de novos fundos.

**Leitura cuidadosa necessária:** nem toda sugestão de cooperativa é uma dor do cooperado, e nem todo pedido de prateleira resolve a dor atual. Recomendação de produto, por exemplo, envolve adequação ao perfil do investidor — suitability — e responsabilidade regulatória. Tesouro Direto, LF e novos fundos ampliam a oferta, mas não corrigem erro, atraso e falta de informação em RDC, LCI e LCA. Separar dor do cooperado, dor da singular e pedido de prateleira é parte da classificação.

O item 4 merece atenção especial já no briefing: **houve reclamação no BACEN** porque o cooperado não conseguiu visualizar o investimento no dia da aplicação. Isso eleva o problema de “insatisfação” para risco de conduta, confiança e supervisão.

### 6.3 Documentação das APIs: o que o back-end expõe hoje

A documentação de serviços mostra os endpoints disponíveis para os canais. Em resumo:

| Serviço | O que retorna ou faz | Observação relevante para o problema |
|---|---|---|
| Detalhes da operação | `valorBruto`, `dataVencimento` apenas como ano no exemplo, `taxaBrutaAnual`, `indexador`, `percentualIndexador` | Não expõe valor líquido, IR, IOF, juros, carência nem vencimento completo |
| Posição da conta | Lista de operações com `idOperacao`, `nome`, `valorAplicado`, `valorBruto`, `quantidade` | Visão resumida; sem líquido, sem datas completas, sem rentabilidade |
| Movimentações da operação | Data, descrição e valor das movimentações de **uma** operação | Histórico é por operação, não consolidado do cliente |
| Aplicação em título | Sucesso informa liquidação até as 17 horas; erro retorna apenas `ERRO_GENERICO` | Cooperado não sabe o motivo da falha nem o próximo passo |
| Resgate em título | Sucesso informa liquidação até as 17 horas e valor efetivado; erro também é genérico | Mesmo problema de comunicação de erro e de estado |
| Títulos disponíveis | Papel, nome, valor mínimo de R$ 1.000 nos exemplos, taxa bruta anual, indexador e percentual | Sem carência, liquidez, risco, garantia, custos ou rendimento líquido estimado |
| Extrato anual e mensal | Solicitação de envio por e-mail | Histórico formal depende de e-mail, não de consulta imediata no canal |
| Cancelamento de operação | Permitido somente entre 00:00 e 17:59 | Janela operacional existe, mas sua comunicação ao cooperado não está documentada |

Três padrões chamam atenção já neste inventário:

- **O contrato expõe bruto, não líquido.** O cooperado planeja com líquido, mas a API documentada entrega bruto.
- **O erro é genérico.** `ERRO_GENERICO` e “Operação não concluída” não distinguem carência, saldo insuficiente, janela operacional, indisponibilidade ou falha técnica.
- **O estado intermediário é fraco.** “Liquidação até as 17 horas” é uma mensagem, não um estado acompanhável da operação com previsão de visibilidade da posição.

### 6.4 Tabelas do banco de dados: o que existe na base

A estrutura das tabelas mostra que a base guarda mais informação do que as APIs expõem.

**Tabela `MOVIMENTO`** contém, entre outros campos: data e data/hora do movimento, cliente, conta, cooperativa, operação, produto, tipo e descrição do movimento, quantidade, PU e valores bruto, IOF, IR e líquido do movimento.

**Tabela `POSICAO`** contém, entre outros campos: data da posição, cliente, conta, cooperativa, operação, produto, indexador, percentual do indexador, taxa anual, data/hora da aplicação, **data completa de vencimento**, **data de fim da carência**, quantidade original e atual, PU de emissão e atual, valor bruto de emissão e atual, juros, IOF, IR e **valor líquido**.

Isso sustenta uma hipótese importante — ainda hipótese, não conclusão: **parte da informação que falta ao cooperado já existe na base, mas não é exposta pelas APIs**. Valor líquido, IR, IOF, juros acumulados, vencimento completo e fim da carência estão na `POSICAO`, mas não aparecem nos contratos documentados. Histórico consolidado também parece derivável da `MOVIMENTO`, que tem cliente, conta e cooperativa, enquanto a API de movimentações é apenas por operação.

Ao mesmo tempo, há informações que **não** aparecem explicitadas nem nas tabelas: risco do produto, garantia aplicável, custos completos, regra de liquidez em linguagem de produto e status detalhado de liquidação/cancelamento. Ou seja, nem tudo é só “expor o campo”: parte pode exigir regra de negócio, conteúdo de produto e desenho de estado.

### 6.5 Backlog já planejado para o trimestre

O planejamento trimestral já contém seis demandas que, estimadas, consumiriam **todo o trimestre**:

1. Evolução da API de aplicação e resgate de renda fixa para melhorar performance;
2. API de histórico de movimentações do cliente em renda fixa;
3. Evolução da carga de dados de saldo para atualização em **D0** em vez de D1;
4. Controle de margem de renda variável para resolução de ponto de **auditoria externa**;
5. API de simulador de investimento;
6. Implementação de cache para APIs de consulta.

Este é o coração do trade-off: **não há capacidade ociosa**. Priorizar uma solução significa adiar, reduzir ou reordenar algo dessa lista — inclusive um item de auditoria externa, que tem natureza de conformidade e não pode ser simplesmente descartado sem discutir risco, prazo e consequência.

Também é preciso notar que várias demandas do backlog se relacionam diretamente com as dores relatadas — performance, histórico, D0, simulador e cache. O problema, portanto, não é ausência total de iniciativas; é saber qual combinação, em qual ordem, ataca o problema raiz sem criar um novo problema. Exemplos de dependência que precisarão ser examinados:

- Cache antes de D0 pode acelerar a entrega de dado desatualizado;
- Simulador antes de líquido, carência e regra tributária bem definidos pode simular errado e aumentar a sensação de engano;
- Histórico sem status da operação pode aumentar a insegurança em vez de reduzi-la;
- Performance de escrita sem tratamento de erro e idempotência pode trocar lentidão por duplicidade ou incerteza.

---

## 7. Restrições conhecidas e restrições a confirmar

### 7.1 Restrições que o enunciado já impõe

- **Escopo de produto:** renda fixa, com RDC, LCI e LCA como produtos considerados.
- **Papel:** Product Owner de investimentos, com foco em serviços, APIs e back-end que sustentem a jornada.
- **Uma única solução priorizada:** a tarefa 3 pede propor soluções e escolher **uma** para priorizar, com justificativa e critérios de decisão.
- **Capacidade:** o backlog planejado já consome todo o trimestre; qualquer priorização exige trade-off explícito.
- **Metas simultâneas:** NPS 90, captação de renda fixa +10% e canais digitais +25%.
- **Entrega do case:** cinco dias corridos após o recebimento, formato livre, rapidez não é critério; o que se avalia é o raciocínio.
- **Não há resposta certa ou errada declarada:** o que se busca é o raciocínio por trás das decisões.

### 7.2 Restrições operacionais visíveis nos materiais

- Liquidação de aplicação e resgate informada até as **17 horas**;
- Cancelamento permitido apenas entre **00:00 e 17:59**;
- Carga de saldo atual em **D1**, com evolução para D0 ainda no backlog;
- Valor mínimo de **R$ 1.000** nos exemplos de títulos disponíveis;
- Baixa performance em endpoints de renda fixa e indisponibilidade da aba de investimentos em horários de pico;
- Erros de aplicação e resgate comunicados de forma genérica;
- Informações indisponíveis na estrutura atual, segundo o próprio enunciado.

### 7.3 O que ainda não sabemos e não devemos inventar

Os materiais não informam, entre outros pontos:

- volume de cooperados, de aplicações e de resgates, nem taxas de erro por motivo;
- NPS atual de renda fixa e de renda variável, tamanho e método da amostra;
- captação atual, ticket médio, distribuição por produto e por cooperativa;
- uso atual dos canais digitais e quanto falta para os +25%;
- latência e disponibilidade dos endpoints por horário, nem causa técnica da lentidão;
- motivos reais por trás dos erros genéricos — carência, saldo, janela, limite, indisponibilidade ou defeito;
- regras completas de cada RDC, LCI e LCA ofertado: carência, liquidez após a carência, resgate parcial, penalidades e custos;
- a relação entre liquidação até as 17 horas e cancelamento permitido até as 17:59: se o cancelamento vale para aplicação, resgate ou ambos, se só no mesmo dia e o que acontece quando a liquidação já ocorreu dentro dessa janela;
- prazo e consequência do ponto de auditoria externa de renda variável;
- esforço, dependências e risco de entrega de cada item do backlog;
- custo de atendimento gerado por dúvidas, erros e reclamações;
- perfil dos cooperados afetados: idade, familiaridade digital, cooperativa, saldo e objetivo.

Um bom trabalho de produto não preenche essas lacunas com invenção. Ele declara a limitação, trabalha com hipóteses explícitas e define como validaria cada uma.

---

## 8. Hipóteses de trabalho — para testar, não para concluir

As hipóteses abaixo nascem da leitura inicial dos materiais. Elas servem para orientar a classificação e a análise de restrições. **Nenhuma delas é ainda o problema raiz.**

1. **Lacuna de exposição de dados:** parte relevante da informação que o cooperado pede — líquido, IR, IOF, juros, vencimento completo e fim da carência — já existe na base, mas não chega ao canal porque as APIs não a expõem.
2. **Regra legítima mal comunicada:** carência e janela de liquidação podem ser regras corretas do produto, mas, invisíveis para o cooperado e combinadas com erro genérico, são percebidas como “dinheiro preso” ou “aplicativo quebrado”.
3. **Conflito de expectativa temporal:** liquidação até as 17h e carga D1 colidem com a expectativa de ver o investimento imediatamente, inclusive no fim de semana. A reclamação no BACEN é o sintoma extremo dessa colisão.
4. **Performance em pico como dor própria:** lentidão de manhã e no fim da tarde, relatada por cooperados e cooperativas, pode ser um problema técnico independente, que cache e evolução de API atacam — desde que o data freshness seja tratado junto.
5. **Barreira de entrada:** valor mínimo de R$ 1.000 pode limitar captação e adoção digital de cooperados com valores menores, mas os materiais não dizem qual é a distribuição de tickets nem se o mínimo é regra de produto, de funding ou de parametrização.
6. **Prateleira como distração:** Tesouro Direto, LF e novos fundos podem ser pedidos legítimos de evolução, mas não corrigem erro, atraso e falta de informação nos produtos atuais; tratá-los como solução do problema atual pode consumir o trimestre sem mover NPS da jornada existente.
7. **Recomendação exige cuidado regulatório:** recomendar produto a um cooperado específico envolve adequação ao perfil, objetivo, prazo e risco. Sem suitability, a recomendação pode aumentar captação no curto prazo e gerar dano de conduta no médio.

Cada hipótese precisa de evidência que a confirme ou a derrube. A classificação dos feedbacks é o primeiro passo para isso; métricas operacionais e de funil seriam o passo seguinte em um cenário real.

---

## 9. Perguntas que a análise precisa responder

Antes de propor qualquer solução, o trabalho precisa responder, com base nos materiais e nas hipóteses declaradas:

1. Qual é o **problema raiz** que explica o maior conjunto de sintomas, e não apenas um sintoma isolado?
2. Quais são as principais dores dos **cooperados** e quais são as principais dores das **cooperativas** — sem misturar os dois atores?
3. O que é sintoma, o que é dor, o que é causa provável e o que é apenas pedido de solução disfarçado?
4. Quais restrições são técnicas, quais são operacionais, quais são regulatórias e quais são de capacidade do time?
5. Quais soluções candidatas existem, e por quais critérios explícitos uma única será priorizada?
6. Como validar, antes e depois, que a solução resolve o problema — com quais métricas, guardrails e sinais de alerta?
7. Como o trabalho se divide em épicos e histórias, com ao menos uma história detalhada em nível executável?
8. O que entra, o que sai e o que muda de ordem no backlog do trimestre — incluindo o destino do ponto de auditoria externa?
9. Quais riscos a solução cria — conduta, liquidez, performance, dado incorreto, expectativa errada — e como eles são mitigados?
10. O que continuaremos sem saber ao final do case, e como isso seria investigado na prática?

---

## 10. As sete tarefas do case

O enunciado pede sete entregas de raciocínio:

1. **Definir o problema raiz** e identificar as principais dores dos cooperados e das cooperativas em renda fixa, com base nos materiais disponíveis.
2. **Analisar restrições técnicas e operacionais**, considerando os serviços disponíveis e o backlog.
3. **Propor soluções e escolher uma única solução priorizada**, incluindo justificativa e critérios de decisão.
4. **Definir como validar** se a solução proposta resolve o problema.
5. **Criar um fluxograma** da solução proposta.
6. **Detalhar a divisão em épicos e/ou histórias de usuário** e detalhar ao menos uma história.
7. **Definir o trade-off e a ordenação do backlog**, considerando as demais demandas do planejamento trimestral.

A ordem importa: problema antes de solução; restrições antes de promessa; critérios antes de priorização; validação antes de declarar sucesso.

---

## 11. Critérios de qualidade para o raciocínio

Sem antecipar a solução, este briefing registra os critérios de qualidade pelos quais o raciocínio deve ser avaliado:

- **Fidelidade às evidências:** toda afirmação sobre o problema deve apontar para o enunciado, um feedback, uma sugestão, uma API, uma tabela ou uma hipótese declarada.
- **Separação de atores:** dor do cooperado, dor da singular e necessidade do sistema não são a mesma coisa.
- **Sintoma não é causa:** “retorna erro” é sintoma; a causa pode ser regra, dado, performance ou comunicação.
- **Pedido não é problema:** “disponibilizar Tesouro Direto” é uma solução proposta por terceiros, não um diagnóstico.
- **Uma solução, não uma lista de desejos:** a priorização precisa de critérios explícitos e de custo de oportunidade.
- **Trade-off honesto:** dizer o que será feito exige dizer o que será adiado, qual risco será aceito e quando a decisão será revisitada.
- **Validação mensurável:** NPS sozinho não valida; é preciso combinar sucesso de tarefa, erro, tempo, contato com suporte, captação líquida, adoção digital e guardrails de conduta.
- **Back-end como produto:** contrato de API, data freshness, estado da operação e mensagem de erro são parte da experiência, não detalhe técnico posterior.
- **Sem invenção de experiência ou de dado:** o que o case não fornece deve ser tratado como lacuna, hipótese ou pedido de evidência.

---

## 12. Materiais-fonte

Os materiais recebidos com o case (não publicados neste repositório) são:

- `candidato.md` — enunciado, contexto, metas, backlog e as sete tarefas;
- `feedbacks-cooperados.md` — os 26 feedbacks dos cooperados;
- `sugestoes-cooperativas.md` — as 11 sugestões das cooperativas;
- `documentacao-apis.md` — a documentação das APIs;
- `tabelas-banco-de-dados.md` — a estrutura das tabelas `MOVIMENTO` e `POSICAO`;
- [`contexto-case.md`](contexto-case.md) — contexto de negócio, produtos e inventário de evidências.
