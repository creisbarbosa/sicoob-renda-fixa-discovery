# Contexto do Projeto — Renda Fixa no SISCOOP TOP BRASIL

> **Antes de ler:** Este documento explica o fundo de negócio, regulatório e técnico necessário para entender o case (o que são RDC, LCI e LCA, como funciona o imposto e como o sistema se organiza). Quem já conhece renda fixa pode ler só as seções de que precisar. Termos estão no [glossário](../entrega/glossario.md).

> Documento de apoio com o **background de negócio, regulatório e técnico** necessário para entender o case e a documentação deste repositório. Ele organiza o contexto; a análise e a solução propostas estão nos documentos de entrega.
>
> Convenção: **[Case]** = fato do enunciado/materiais · **[Externo]** = conceito ou regra de mercado/regulação · **[Hipótese]** = interpretação a validar.
> Regras tributárias e prazos regulatórios mudam; confirme a vigência nas fontes oficiais antes de citar.

## Sumário

1. [Visão geral do case](#1-visão-geral-do-case)
2. [Mapa dos documentos](#2-mapa-dos-documentos)
3. [Ecossistema cooperativo e regulação](#3-ecossistema-cooperativo-e-regulação)
4. [Economia da captação](#4-economia-da-captação)
5. [Produtos de renda fixa](#5-produtos-de-renda-fixa)
6. [Produtos citados fora do escopo](#6-produtos-citados-fora-do-escopo)
7. [Conceitos de back-end e dados](#7-conceitos-de-back-end-e-dados)
8. [Inventário do case: dados, APIs e lacunas](#8-inventário-do-case-dados-apis-e-lacunas)
9. [Jornada do cooperado](#9-jornada-do-cooperado)
10. [Hipóteses de causa e evidências que faltam](#10-hipóteses-de-causa-e-evidências-que-faltam)
11. [Métricas e validação](#11-métricas-e-validação)
12. [Glossário](#12-glossário)
13. [Fontes](#13-fontes)

---

## 1. Visão geral do case

- **Organização (fictícia):** SISCOOP TOP BRASIL, sistema cooperativo tradicional em modernização dos canais de internet banking e mobile. **[Case]**
- **Vaga:** Analista de Produtos Sênior (Investimentos), Sicoob, código 187549.
- **Papel assumido no case:** Product Owner de investimentos (termo do enunciado), com foco em serviços, APIs e back-end que sustentam a jornada do cooperado e as necessidades das cooperativas. **[Case]**
- **Escopo:** renda fixa — **RDC, LCI e LCA**. **[Case]**
- **Metas do ano:** NPS 90 na experiência digital; +10% de captação em renda fixa; +25% de uso de canais digitais. **[Case]**
- **Problema declarado:** NPS de renda fixa pior que o de renda variável; reclamações sobre (a) informação insuficiente, (b) demora na atualização e (c) erros em movimentações; baixa performance em endpoints de renda fixa e informações indisponíveis na estrutura atual. **[Case]**
- **Backlog já planejado (ocupa todo o trimestre):** performance da API de aplicação/resgate; API de histórico de movimentações; carga de saldo em D0 (hoje D1); controle de margem de renda variável (auditoria externa); API de simulador; cache nas APIs de consulta. **[Case]**
- **Entrega esperada (7 tarefas):** problema raiz e dores; restrições; solução única priorizada; validação; fluxograma; épicos e histórias; trade-off e ordenação do backlog. Detalhes no enunciado do case (`candidato.md`), que não é publicado neste repositório.

## 2. Mapa dos documentos

| Arquivo | Conteúdo | Origem |
| --- | --- | --- |
| `candidato.md` | Contexto, metas, backlog, tarefas | `case_produtos_candidato.pdf` |
| `documentacao-apis.md` | 10 serviços documentados | `case_produtos_documentacao.pdf` |
| `feedbacks-cooperados.md` | 26 feedbacks | `case_produtos_cooperados.xlsb` |
| `sugestoes-cooperativas.md` | 11 sugestões | `case_produtos_cooperativas.xlsb` |
| `tabelas-banco-de-dados.md` | Tabelas `MOVIMENTO` e `POSICAO` | `case_produtos_tabelas.xlsb` |

## 3. Ecossistema cooperativo e regulação

### 3.1 Quem faz o quê no Sistema Financeiro Nacional **[Externo]**

| Instituição | Papel | Relevância no case |
| --- | --- | --- |
| **CMN** | Normas de moeda, crédito e sistema financeiro | Prazos de LCI/LCA, LF, organização das cooperativas |
| **BCB** | Autoriza e supervisiona bancos e cooperativas; conduta; pagamentos | Captação, liquidez, reclamações de clientes |
| **CVM** | Mercado de valores mobiliários e proteção do investidor | Fundos, distribuição, suitability |
| **B3** | Registro, custódia, liquidação; divulga a Taxa DI (CDI) | CDI, Tesouro Direto |
| **Tesouro Nacional** | Emissor da dívida pública federal | Tesouro Direto |
| **FGCoop / FGC** | Garantia limitada de créditos elegíveis | RDC, LCI, LCA (FGCoop em cooperativas; FGC em bancos) |

Um RDC é captação de instituição supervisionada pelo BCB. Um fundo envolve gestor, administrador, distribuidor e regras da CVM. O Tesouro Direto envolve título público, B3 e instituição intermediária. Misturar esses regimes gera promessas erradas sobre garantia, liquidez e responsabilidade.

### 3.2 Estrutura cooperativa **[Externo]**

| Nível | Função |
| --- | --- |
| **Cooperativa singular** | Relacionamento, conta, captação, crédito, balanço próprio. É onde nasce a dor e onde o cooperado é "dono e cliente" |
| **Cooperativa central** | Integra singulares: apoio, padronização regional, supervisão auxiliar |
| **Confederação / centro cooperativo** | Coordenação nacional: normas, tecnologia, marca, serviços |
| **Banco cooperativo** | Tesouraria, produtos, acesso a mercados |
| **DTVM** | Distribui/administra produtos de investimento (fundos) sob lógica CVM |

- Base legal: Lei Complementar 130/2009 (alterada pela LC 196/2022) e Resolução CMN 5.051/2022.
- O cooperado é dono e usuário; integraliza capital social; vota em assembleia (em regra, um cooperado, um voto).
- **Sobras** são o resultado positivo destinado conforme assembleia/estatuto. **Não são taxa contratada do RDC** e não devem ser comunicadas como rentabilidade do produto.
- **Capital social** não é aplicação financeira comum: não prometer liquidez ou cobertura de fundo garantidor sem verificar a regra.
- Singulares diferem em porte, região, vocação (agro/urbana), maturidade digital e liquidez. Uma solução sistêmica deve parametrizar sem fragmentar o contrato de API.

### 3.3 Conduta, reclamações e compliance **[Externo]**

- Fluxo típico de reclamação: SAC → ouvidoria → reclamação ao BCB. Reclamações procedentes alimentam a supervisão e indicadores públicos.
- A reclamação ao BACEN citada no case (cooperado sem visualizar o investimento no dia em que investiu) é um risco regulatório e reputacional, não apenas um problema de NPS.
- **Suitability** (Resolução CVM 30/2021): recomendação personalizada exige adequação ao perfil (objetivo, prazo, situação financeira, conhecimento). Informação educacional genérica e ordenação neutra por critério do usuário são diferentes de recomendar.
- **Resgate automático e agendamento** exigem mandato claro, limites, revogação e trilha de auditoria.
- Também são relevantes: PLD/KYC, autenticação, autorização por conta/cooperativa (impedir acesso cruzado), antifraude, LGPD, retenção de logs e minimização de dados.
- **Auditoria externa** pode tornar um item obrigatório e com prazo. É preciso separar "não quero" de "não posso adiar".

## 4. Economia da captação

Quando o cooperado aplica em RDC/LCI/LCA, ele **investe**; para a singular, entra **captação (funding)**: recurso que financia crédito, compõe liquidez e tem custo. **[Externo]**

| Dimensão | Pergunta de gestão |
| --- | --- |
| Volume | Quanto captar para sustentar crédito e liquidez? |
| Custo | Taxa paga versus retorno do crédito e despesas |
| Prazo | Vencimento/carência compatível com os ativos? |
| Liquidez | Quanto pode sair hoje, amanhã, no pico? |
| Concentração | Poucos grandes aplicadores ou base pulverizada? |
| Canal | Custo e qualidade da venda (agência, gerente, app) |
| Relacionamento | Aplicação isolada ou principalidade do cooperado? |

- A meta de **+10%** deve ser lida como captação **líquida e saudável** (aplicações − resgates/vencimentos), não apenas aplicações brutas.
- Liquidez diária exige mais caixa; carência dá previsibilidade, mas reduz a flexibilidade do cooperado; vencimentos concentrados e grandes aplicadores pressionam a tesouraria.
- Mínimo alto seleciona ticket maior e reduz custo de atendimento, mas exclui pequenos aplicadores. Mínimo baixo amplia a base, mas exige automação.
- Promessas de D0, resgate automático ou redução de mínimo precisam passar por tesouraria/ALM.

## 5. Produtos de renda fixa

**Ideia central:** investir em renda fixa é emprestar dinheiro a uma cooperativa, banco ou governo e recebê-lo de volta com juros. "Fixa" não significa risco zero nem valor diário imóvel. **[Externo]**

### 5.1 Conceitos básicos

| Termo | Significado |
| --- | --- |
| Principal | Valor aplicado, sem os juros |
| Valor bruto / líquido | Antes / depois de imposto e custos. O líquido é o que importa para comparar |
| Emissor | Quem emite o produto e deve o dinheiro |
| Vencimento | Data final do contrato |
| **Carência** | Período inicial em que o resgate é proibido. **Não é o vencimento** |
| Liquidez | Facilidade de voltar a ter o dinheiro na conta (diária, após carência ou só no vencimento) |
| Lastro | Créditos que sustentam a emissão (imobiliário na LCI, agro na LCA) |
| Indexador | "Régua" da remuneração (CDI, IPCA) |
| PU | Preço unitário. Valor total = quantidade × PU |

### 5.2 Formas de remuneração

| Tipo | Exemplo | Atenção |
| --- | --- | --- |
| Prefixado | 15% a.a. | Valor conhecido no vencimento; saída antecipada pode perder em produtos marcados a mercado |
| Pós-fixado | 100% do CDI | Acompanha juros; valor final desconhecido |
| Híbrido | IPCA + 6% a.a. | Protege poder de compra; preço oscila antes do vencimento |

"90% do CDI" é 90% da taxa de referência, com capitalização por dias úteis; não é taxa fixa nem lucro garantido. Comparar 15% pré com 100% do CDI sem prazo, imposto e liquidez é incompleto.

### 5.3 RDC, LCI e LCA

| Pergunta | RDC | LCI | LCA |
| --- | --- | --- | --- |
| Nome | Recibo de Depósito Cooperativo | Letra de Crédito Imobiliário | Letra de Crédito do Agronegócio |
| Emissor / devedor | Cooperativa | Instituição emissora (banco ou cooperativa) | Instituição emissora |
| Destino dos recursos | Crédito geral aos cooperados | Créditos imobiliários (lastro) | Créditos do agro (lastro) |
| Resgate | Conforme a modalidade (diária, carência ou vencimento) | Só após carência mínima | Só após carência mínima |
| Carência mínima (CMN) | Definida pela oferta | 6 meses; 36 meses se corrigida mensalmente por índice de preços | 6 meses; 12 meses se corrigida por índice de preços |
| IR pessoa física | Tabela regressiva | Isento (Lei 11.033/2004) | Isento (Lei 11.033/2004) |
| Garantia na cooperativa | FGCoop até R$ 250 mil | FGCoop até R$ 250 mil | FGCoop até R$ 250 mil |

- O RDC é o equivalente cooperativo do CDB bancário (emissor, garantidor e relação de propriedade diferem: FGC no banco, FGCoop na cooperativa).
- Após a carência, a liquidez da LCI/LCA depende do contrato.
- **Garantia (FGCoop/FGC):** cobre créditos elegíveis até R$ 250 mil por CPF/CNPJ por instituição, em intervenção/liquidação. Não cobre oscilação de mercado, inflação nem falta de liquidez por carência.

### 5.4 Tributação

**IR regressivo (RDC, CDB, Tesouro e outros tributados):**

| Prazo | Alíquota |
| --- | ---: |
| Até 180 dias | 22,5% |
| 181 a 360 dias | 20% |
| 361 a 720 dias | 17,5% |
| Acima de 720 dias | 15% |

- O IR incide apenas sobre o rendimento e é descontado automaticamente no resgate.
- **IOF:** apenas em resgates nos primeiros 30 dias (regressivo até zero no 30º dia).
- **Comparação justa é líquida, no mesmo prazo.** Exemplo (R$ 10.000, CDI hipotético constante de 13,65% a.a., um ano): RDC a 100% do CDI rende ≈ R$ 1.365 brutos, IR de 17,5% ≈ R$ 239, líquido ≈ R$ 1.126; LCA isenta a 90% do CDI rende ≈ R$ 1.221. Um percentual bruto maior pode entregar líquido menor. É ilustração aritmética, não promessa.
- Mostrar só bruto superestima o resgate. Rotular como "líquido estimado para resgate hoje, após IR/IOF".

> [!WARNING]
> **Mudança tributária (Lei nº 15.588/2026).** O PL 6.155/2026 virou a Lei nº 15.588/2026, sancionada sem vetos em 15/12/2026 e publicada no DOU em 16/12/2026. Ela prevê IR de 5% sobre rendimentos de novas LCI/LCA (e CRI, CRA e LIG) emitidas a partir de 01/01/2027, preservando títulos emitidos/integralizados até 31/12/2026. Falta a regulamentação, e os veículos divergem no critério de transição (emitido e integralizado, ou totalmente pago); isso segue como `TBD bloqueante` (`P17`) para a exibição da alíquota nova. A regra tributária é versionada por **data de emissão**, não só por tipo de produto.

> **Fontes (consulta em 16/12/2026).** [Planalto](https://www.gov.br/planalto/pt-br/acompanhe-o-planalto/noticias/2026/12/governo-sanciona-pl-que-avanca-no-equilibrio-fiscal-e-corrige-distorcoes-tributarias) (sanção sem vetos, publicação no DOU em 16/12); [SpaceMoney](https://www.spacemoney.com.br/economia/legislacao/lei-15588-tributacao-lca-cra-2027) (IR de 5% a partir de 01/01/2027 e critério de transição); [Seu Dinheiro](https://www.seudinheiro.com/2026/renda-fixa/ir-em-lci-e-lca-vira-lei-e-quem-tem-renovacao-automatica-no-banco-pode-cair-na-regra-sem-perceber-rmjk/) (a lei não trata de reabertura de emissão, nova série nem renovação automática). O texto integral da lei não foi consultado; confirmar no DOU. O desenho do produto não depende do resultado, porque a regra é versionada por data de emissão; ver `P17` em [`epicos-historias.md`](../handoff/epicos-historias.md).

### 5.5 Riscos que precisam ser explicados ao cooperado

Crédito (emissor não paga) · Liquidez (não conseguir sair ou só com perda) · Mercado/juros (preço cai antes do vencimento) · Inflação · Reinvestimento · Concentração · Operacional (erro, atraso, indisponibilidade, fraude) · Regulatório/tributário.

### 5.6 Marcação na curva × a mercado

- **Na curva:** o PU evolui pela taxa contratada. É o caso típico de depósito a prazo mantido com o emissor (RDC com resgate pelo valor acumulado conforme o contrato).
- **A mercado:** o PU reflete o preço que compradores pagariam hoje. Se os juros sobem, títulos pré/IPCA+ antigos caem de preço (típico de títulos públicos negociados).
- Liquidez diária não elimina perda em produtos marcados a mercado.

## 6. Produtos citados fora do escopo

Aparecem nas sugestões das cooperativas, mas **não corrigem** os erros, atrasos e lacunas de informação em RDC/LCI/LCA:

| Produto | O que é | Observações |
| --- | --- | --- |
| **Tesouro Direto** | Programa do Tesouro Nacional/B3: títulos públicos federais para pessoa física, por instituição habilitada (Selic, Prefixado, IPCA+, juros semestrais, RendA+, Educa+) | Emissor é a União; não há FGC/FGCoop; custódia B3 de 0,20% a.a. (com isenções, p.ex. Tesouro Selic até R$ 10 mil por CPF); IR regressivo; venda antecipada pelo preço de mercado. **Retém o cooperado no canal, mas o recurso vai à União e não vira captação da cooperativa** — tensão com a meta de captação |
| **LF** (Letra Financeira) | Captação de longo prazo | Mínimo R$ 50 mil (sem subordinação), vencimento mínimo de 24 meses, sem resgate antecipado, sem FGC/FGCoop. Ticket alto, poucos cooperados |
| **Fundos de investimento** | Cotas de condomínio com gestor e regulamento | Sem FGC/FGCoop; taxa de administração; come-cotas em muitos casos; distribuição de produto de terceiros com suitability CVM |
| **Margem de renda variável** | Garantia/controle de operações alavancadas | Item do backlog por ponto de **auditoria externa**; não é dor direta de renda fixa, mas pode ser obrigação com prazo |

## 7. Conceitos de back-end e dados

- **Posição × movimentação × extrato:** posição é a "foto" em uma data-base; movimentação é o "filme" (aplicação, resgate, juros, imposto, cancelamento, vencimento); extrato é a visão consolidada de um período; informe de rendimentos é o documento fiscal anual. Confiança nasce da conciliação: posição inicial + aplicações − resgates + rendimento − impostos = posição final.
- **D0 × D1:** D0 é o dia da operação; D1 é o dia útil seguinte. Uma carga D1 pode vir de batch noturno, core legado, conciliação ou regra de liquidação. Para o cooperado, dinheiro debitado e invisível parece sumido.
- **Estados de uma operação** que um sistema maduro distingue: solicitado, aceito, pendente de liquidação, liquidado, rejeitado, cancelado, estornado. A mensagem "liquidação até as 17h" sem status consultável deixa sexta à noite, fins de semana e feriados sem resposta.
- **Performance:** medir por percentis (p50, p95, p99), taxa de erro, timeout e saturação — não apenas média. Os picos relatados são manhã e fim de tarde.
- **Cache e data freshness:** cache acelera leitura repetida, mas pode entregar posição velha. Data freshness é há quanto tempo o dado foi atualizado; a métrica correspondente é a idade/defasagem do dado (data age/lag), que deve ser exibida como data-base. Requer definição do que é cacheável (catálogo × saldo pessoal), TTL, invalidação após aplicação/resgate, chave por cooperativa/conta (isolamento de dados), exibição de "atualizado em" e degradação graciosa.
- **Erros tratáveis:** separar erro de negócio esperado (carência vigente, fora de janela, saldo insuficiente, abaixo do mínimo, operação já liquidada) de falha técnica, com código estável, mensagem ao usuário, ação sugerida e detalhe para suporte.
- **Idempotência:** repetir uma requisição (timeout/retry) não pode aplicar ou resgatar duas vezes. Chave de idempotência, protocolo e consulta de status protegem dinheiro e confiança.
- **Observabilidade:** logs estruturados sem dados sensíveis, métricas, traces, alertas, SLO. Sem telemetria por cooperativa, produto, endpoint e código de erro, a priorização vira opinião.
- **API como produto:** versionamento, paginação, filtros, códigos de erro, autorização, rate limit. Adicionar campo sem semântica (ex.: líquido sem data-base) cria um novo problema.
- **Testes críticos:** virada de mês/ano, feriado, fim de semana, resgate parcial, vencimento, carência, IOF, faixas de IR, operação fora de janela, retry e pico.

## 8. Inventário do case: dados, APIs e lacunas

### 8.1 APIs documentadas e o que não expõem

| Serviço | Entrada | Resposta documentada | Lacuna visível |
| --- | --- | --- | --- |
| `GET .../operacoes/{id}/detalhes` | id da operação | valor bruto; vencimento (só ano, ex. `2029`); taxa bruta anual; indexador; percentual | Sem líquido, IR/IOF, carência, liquidez, risco, custos |
| `GET .../cooperativas/{coop}/contas/{conta}/posição` | cooperativa e conta | nome, valor aplicado, valor bruto, quantidade | Sem vencimento, carência, líquido, rentabilidade |
| `GET .../clientes/{id}/posição` | id do cliente | id da operação e valor bruto | Muito reduzida |
| `GET .../operacoes/{id}/movimentações` | id da operação | data, descrição, valor | Por operação, não consolidado do cliente; sem status/liquidação |
| `POST .../titulos/aplicar` | título e valor | sucesso e "liquidação até as 17 horas"; id da operação | Erro genérico; sem protocolo, status, motivo |
| `POST .../titulos/resgatar` | id da operação e valor | sucesso, liquidação até 17h, valor efetivado | Erro genérico; sem prévia líquida, carência ou regra violada |
| `POST .../títulos/disponíveis` | id do cliente | id do papel, nome, mínimo (R$ 1.000), taxa bruta, indexador, percentual | Sem vencimento completo, carência, liquidez, tributação, garantia, risco |
| `POST .../extratos/anual` e `/mensal` | cliente, período, e-mail | `ENVIADO` | Sem download, status, prazo, reenvio |
| `POST .../operacoes/{id}/cancelar` | id da operação | "Cancelamento solicitado" | Só 00:00–17:59; sem status final, motivo de recusa nem relação explicada com a liquidação até as 17h |

**Erro de aplicação e resgate:** o contrato retorna apenas `{"codigo": "ERRO_GENERICO", "mensagem": "Operação não concluída"}`. Não distingue carência, saldo insuficiente, fora de janela, limite, indisponibilidade, validação ou falha técnica; o canal não consegue orientar o próximo passo.

### 8.2 Dado que existe na base × dado exposto pela API

| Informação | Base de dados | API documentada |
| --- | --- | --- |
| Vencimento completo | Sim (`DATA_VENCIMENTO`) | Só o ano no detalhe |
| Fim da carência | Sim (`DATA_FIM_CARENCIA`) | Não aparece |
| Valor líquido | Sim (`VALOR_LIQUIDO`) | Não aparece |
| IR e IOF | Sim | Não aparecem |
| Juros acumulados | Sim (`VALOR_JUROS`) | Não aparece |
| PU emissão/atual | Sim | Não aparece |
| Quantidade original/atual | Sim | Só quantidade na posição |
| Histórico consolidado | `MOVIMENTO` tem cliente/conta/cooperativa | API só por operação |
| Rentabilidade % e vs. CDI | Derivável com regra e série do CDI | Não aparece |
| Risco, garantia, custos, liquidez | Não explicitado nas tabelas | Não aparece |
| Status de liquidação/cancelamento | Não explicitado | Apenas mensagem textual |

**[Hipótese]** Parte da dor pode ser **lacuna de exposição e de contrato de API**, e não ausência de dado. Outra parte pode ser regra de negócio, liquidação, performance ou comunicação. Separar essas causas é parte do trabalho de análise.

### 8.3 Leitura das fontes de dor

**Feedbacks dos cooperados** (ver todos) agrupam-se, preliminarmente, em temas **[Hipótese de categorização]**. Esta é uma leitura preliminar de contexto, anterior à classificação item a item; onde ela divergir de [`analise-classificacao-feedbacks.md`](analise-classificacao-feedbacks.md), vale a análise, que registra mecanismo, confiança e itens contestáveis:

| Tema | Feedbacks (nº) |
| --- | --- |
| Erro ao aplicar/resgatar | 3, 15, 19 |
| Dinheiro "preso" / carência não compreendida | 6, 13 |
| Dado atrasado / invisível após aplicar (D1) | 9, 17, 18, 20 |
| Lentidão em horários de pico | 16 |
| Falta de informação, custos, risco, explicação de produto | 5, 12, 23, 24, 25, 26 |
| Líquido ausente (só bruto), comparação difícil | 21, 22 |
| Histórico incompleto | 11 |
| Funcionalidades pedidas (simulação, filtros, alertas) | 1, 2, 4 |
| Valor mínimo | 7, 8 |
| Usabilidade geral / outros | 10, 14 |

**Sugestões das cooperativas** (ver todas): classificar entre dor do cooperado/da singular (4, 8, 6) e pedido de solução ou de prateleira (1, 3, 5, 7, 9, 11), com 2 e 10 sendo dados de rentabilidade.

> [!IMPORTANT]
> Os 26 feedbacks e 11 sugestões são amostra **qualitativa**, sem denominador, período, canal, cooperativa, perfil ou severidade. Mostram a **existência** de dores, não sua **prevalência**. Qualquer priorização deve declarar essa limitação.

Observações da amostra:

- O feedback 13 chama o produto de "CDB 2029", sinal possível de que o cooperado não compreendeu o produto (RDC) nem sua carência.
- O feedback 14 compara com o app do Sicoob (referência competitiva).
- A sugestão 4 menciona reclamação no BACEN (risco regulatório).
- A sugestão 8 e o feedback 16 convergem em lentidão nos horários de pico.

## 9. Jornada do cooperado

1. **Descobrir:** objetivo, reserva, prazo e necessidade de liquidez.
2. **Comparar:** taxa, líquido estimado, carência, vencimento, risco, garantia, mínimo.
3. **Simular:** valor, prazo, resgate antecipado, imposto, cenário de CDI.
4. **Aplicar:** saldo, janela, confirmação, protocolo, status de liquidação.
5. **Acompanhar:** posição, rendimento, rentabilidade, histórico, documentos.
6. **Resgatar:** elegibilidade, prévia líquida, janela, destino, status.
7. **Vencer/renovar:** alerta, destino automático ou manual, nova decisão.
8. **Declarar:** informe de rendimentos, extrato, posição em 31/12.

Uma falha em qualquer etapa contamina as seguintes: vender LCA sem carência clara gera erro de resgate meses depois; aplicar sem status gera "cadê meu dinheiro" no fim de semana.

Boas práticas: linguagem simples, números com data-base, explicação progressiva, acessibilidade, confirmação reforçada para carência longa, canal assistido para quem não usa o app, alertas opt-in sem excesso. Cooperados variam em renda, idade, letramento financeiro/digital, região e ticket.

## 10. Hipóteses de causa e evidências que faltam

### 10.1 Da dor ao problema raiz (método)

- **Sintoma:** "retorna erro". **Dor:** não consigo acessar meu dinheiro e não sei por quê. **Causa possível:** carência não exposta + erro genérico. **Problema raiz candidato:** o contrato de dados/regras não comunica elegibilidade e estado da operação.
- Um bom problema raiz explica vários sintomas, aponta mecanismo causal, é falsificável e indica onde intervir. "App ruim" não explica nada; "falta Tesouro" é solução disfarçada.
- Dependências entre itens do backlog: cache antes de D0 pode acelerar dado velho; simulador antes de líquido/carência pode simular errado; histórico sem status pode aumentar a insegurança; performance de escrita sem idempotência pode duplicar operação.

### 10.2 Dados a levantar antes de decidir

Volume e taxa de erro por código; funil de aplicação/resgate; latência p95/p99 por horário; reclamações por tema e cooperativa; NPS com amostra e verbatins; captação líquida por produto/ticket/canal; abandono; contatos no SAC/agência; perfil digital; custo de atendimento; se a taxa e o mínimo de R$ 1.000 são regras sistêmicas ou parâmetros locais.

### 10.3 Critérios de priorização possíveis

Impacto nas metas (NPS, captação líquida, adoção digital) · severidade e alcance da dor · risco regulatório, auditoria e liquidez · esforço e dependências · reversibilidade e aprendizado · equidade entre singulares · custo de oportunidade. Frameworks como RICE/WSJF organizam, mas não substituem julgamento. Item de auditoria com prazo é **restrição**, não item pontuável comum.

## 11. Métricas e validação

- **NPS** = % promotores (9–10) − % detratores (0–6), de −100 a 100. A meta 90 é altíssima. Combinar com CSAT, esforço, sucesso de tarefa, tempo, erros, contatos ao suporte e verbatins; separar renda fixa de renda variável e aplicação de resgate/consulta.
- **Captação:** bruta (aplicações) × líquida (aplicações − resgates/vencimentos); saldo médio; novos aplicadores e recorrência; ticket mediano.
- **Adoção digital:** cooperados ativos digitais / base elegível; transações digitais / total; sucesso sem ajuda.
- **Funil:** viu produto → comparou/simulou → iniciou → confirmou → liquidou → visualizou → resgatou com sucesso. Medir conversão, abandono, erro por código, latência p95/p99, tempo até visualizar, contatos por mil operações.
- **Guardrails:** reclamações BCB/ouvidoria, erro financeiro, duplicidade, resgate indevido, quebra de suitability, liquidez da singular, custo de captação, concentração, incidentes.
- **Validação:** antes/depois com grupo comparável; piloto em singulares representativas; rollout gradual; critério de sucesso pré-registrado; janela que cubra o ciclo de aplicação/resgate; atenção a sazonalidade, campanhas de taxa, Selic e viés de cooperativa voluntária. Complementos: teste de compreensão (o cooperado explica carência, líquido e vencimento?), contatos repetidos ao suporte, captação líquida e custo por real captado.

## 12. Glossário

| Termo | Significado |
| --- | --- |
| ALM | Gestão de ativos e passivos, prazos, taxas e liquidez |
| Batch | Processamento em lote, muitas vezes noturno |
| Carência | Período inicial sem resgate permitido |
| CDI / Taxa DI | Referência de juros de curto prazo, divulgada pela B3 |
| Cupom | Parcela de juros paga antes do vencimento |
| D0 / D1 | Dia da operação / dia útil seguinte |
| Emissor | Quem emite o produto e deve o dinheiro |
| FGCoop / FGC | Fundos garantidores (cooperativas / bancos) |
| Funding | Captação que financia ativos e liquidez |
| Idempotência | Repetir uma requisição sem duplicar o efeito financeiro |
| Indexador | Régua do rendimento (CDI, IPCA) |
| JTBD | *Jobs to be done*: o que o usuário tenta realizar |
| Lastro | Crédito que sustenta a emissão (imóvel, agro) |
| Liquidação | Efetivação financeira e transferência de titularidade |
| Liquidez | Facilidade de voltar a ter o dinheiro na conta |
| Marcação a mercado | Valor pelo preço atual de negociação |
| NPS | Promotores menos detratores |
| Principal | Valor aplicado, sem juros |
| PU | Preço unitário |
| Singular | Cooperativa de base, de relacionamento com o cooperado |
| Sobras | Resultado positivo destinado conforme assembleia/estatuto |
| Suitability | Adequação do produto ao perfil e objetivo do cliente |
| TTL | Tempo de vida de um dado em cache |
| Valor bruto / líquido | Antes / depois de imposto e taxas |

## 13. Fontes

Consulta em 14/12/2026. Confirme vigência antes de citar.

**Oficiais e normativas**

- BCB — Cooperativas de crédito: <https://www.bcb.gov.br/pre/composicao/coopcred.asp?frame=1>
- Resolução CMN 5.051/2022 (organização e funcionamento de cooperativas): <https://www.sicredi.com.br/media/coop/filer_public/2024/03/01/resolucao_conselho_monetario_nacional_no_5051_de_2022.pdf>
- Lei Complementar 196/2022: <https://portaldalegislacao.presidencia.gov.br/ccivil_03/leis/lcp/lcp196.htm>
- Lei Complementar 130/2009: <https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp130.htm>
- Resolução CVM 30/2021 (suitability): <https://conteudo.cvm.gov.br/export/sites/cvm/legislacao/resolucoes/anexos/001/resol030consolid.pdf>
- BCB — Manual da Supervisão, SFN: <https://www3.bcb.gov.br/gmn/visualizacao/downloadRelatorio.do?method=downloadRelatorioItemManualPublico&itemManualId=3>
- BCB — Nota técnica de reclamações: <https://www.bcb.gov.br/content/meubc/Documents/nota-tecnica-reclamacoes-24.pdf>
- BCB — Uso das reclamações: <https://www.bcb.gov.br/nor/relcidfin/docs/art10_uso_das_reclamacoes.pdf>
- Tesouro Direto — Regras e regulamento: <https://www.tesourodireto.com.br/sobre-o-tesouro/regras-e-regulamento>
- B3 — Tarifas do Tesouro Direto: <https://www.b3.com.br/pt_br/produtos-e-servicos/tarifas/tarifas-de-tesouro-direto/>

**Institucionais (Sicoob)**

- RDC: <https://www.sicoob.com.br/web/blog/b/rdc-no-sicoob-como-investir-e-por-que-vale-a-pena->
- FGCoop: <https://www.sicoob.com.br/web/sicoobcoopemg/fgcoop>
- Reserva de emergência: <https://www.sicoob.com.br/web/blog/b/reserva-de-emergencia>
- Apresentação institucional: <https://www.sicoob.com.br/documents/d/relacaocooperados/apresentacao_sicoob?download=true>
- Renda fixa (RDC, LCI, LCA): <https://www.sicoob.com.br/web/sicoobes/investimentos-voce/-/asset_publisher/CkzUFuuzBPzi/content/id/189155780>

**Complementares e jornalísticas (mudança tributária de LCI/LCA)**

- UOL Economia: <https://economia.uol.com.br/mais/ultimas-noticias/2026/12/12/adeus-a-isencao-lca-lci-lig-cra-e-cri-pagarao-5-de-ir-a-partir-de-2027.htm>
- Contábeis: <https://www.contabeis.com.br/noticias/81674/lci-e-lca-terao-ir-de-5-sobre-rendimentos-a-partir-de-2027>
- Business Week: <https://businessweek.com.br/2026/12/11/veja-tributacao-antes-e-depois-da-mudanca-em-isentos/>
- Lucas Canuto Advogados: <https://www.lucascanuto.adv.br/publicacoes/lci-lca-imposto-de-renda-5-pacote-fiscal-2027/>
