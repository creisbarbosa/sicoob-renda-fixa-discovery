<p align="center">
  <img src="assets/sicoob-logo-readme.png" alt="Sicoob" width="240">
</p>

<h1 align="center">Renda fixa: ver, entender e confirmar o que foi investido</h1>

<p align="center">
  Proposta de produto para melhorar a experiência de investir em RDC, LCI e LCA<br>
  no aplicativo e no internet banking de um sistema cooperativo.
</p>

<p align="center">
  <a href="https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html"><img alt="Abrir a entrega do case" src="https://img.shields.io/badge/%E2%96%B6%20Abrir%20a%20entrega%20do%20case-003641?style=for-the-badge"></a>
</p>

<p align="center">
  <sub>Arquivo da entrega: <a href="entrega/entrega-case.html"><code>entrega/entrega-case.html</code></a></sub>
</p>

> **Proposta para case.** O **SISCOOP TOP BRASIL** é um sistema cooperativo fictício. Este repositório é uma proposta de produto e de back-end para o case de Analista de Produtos Sênior (Investimentos), vaga 187549. Não é oferta, recomendação nem contrato de produção.

## A ideia em 30 segundos

| O problema | A solução | O que a proposta decide |
|---|---|---|
| O cooperado não consegue **ver, entender nem confirmar** o que aconteceu com o dinheiro que já investiu. Os dados existem no sistema, mas o aplicativo não os mostra. | Uma **posição de renda fixa confiável e acompanhável**: fase de cada pedido, valor bruto e líquido, vencimento, carência e a data a que cada número se refere. | O que **entra no trimestre**, o que **fica no backlog** e o que **nunca sai**, em ordem de prioridade e com dono para cada pendência. |

<p align="center">
  <img alt="26 relatos analisados" src="https://img.shields.io/badge/26-relatos%20analisados-00ae9d?style=flat-square">
  <img alt="11 sugestões" src="https://img.shields.io/badge/11-sugest%C3%B5es%20das%20cooperativas-00ae9d?style=flat-square">
  <img alt="8 alternativas (fora o plano atual, que é referência)" src="https://img.shields.io/badge/8-alternativas%20comparadas%20(fora%20o%20plano%20atual)-003641?style=flat-square">
  <img alt="7 histórias" src="https://img.shields.io/badge/3%20%C3%A9picos%20%C2%B7%207%20hist%C3%B3rias-003641?style=flat-square">
  <img alt="61 critérios" src="https://img.shields.io/badge/61-crit%C3%A9rios%20de%20aceite-7db61c?style=flat-square">
</p>

## As 7 tarefas do case

| # | Tarefa | O que responde | Ver na entrega |
|---|---|---|---|
| 1 | Problema raiz e dores | Por que os cooperados estão insatisfeitos e onde a dor se concentra | [Tarefa 1](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t1) |
| 2 | Restrições | O que limita a solução: técnica, dados, operação, regulação e capacidade | [Tarefa 2](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t2) |
| 3 | Solução priorizada | Qual solução foi escolhida, entre oito alternativas (mais o plano atual como referência), e por quê | [Tarefa 3](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t3) |
| 4 | Validação | Como saber se funcionou e quando expandir, ajustar, pausar ou reverter | [Tarefa 4](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t4) |
| 5 | Fluxograma | O caminho do cooperado ao aplicar ou resgatar, inclusive quando algo falha | [Tarefa 5](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t5) |
| 6 | Épicos e histórias | O que será construído e quando cada história está pronta | [Tarefa 6](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t6) |
| 7 | Trade-off do backlog | O que sai primeiro se faltar capacidade, em quais ondas e com que dependências | [Tarefa 7](https://creisbarbosa.github.io/sicoob-renda-fixa-discovery/entrega/entrega-case.html#t7) |

A página também traz a **API navegável (Swagger)**, os diagramas e os riscos.

## Onde está cada coisa

| Pasta | O que tem | Para quem |
|---|---|---|
| [`entrega/`](entrega/) | A entrega do case em uma página e o [glossário](entrega/glossario.md), com os termos em português simples | Todos: comece aqui |
| [`descoberta/`](descoberta/) | Contexto, método e classificação das evidências (relatos e sugestões) | Quem quer ver como o problema foi encontrado |
| [`solucao/`](solucao/) | Restrições, alternativas comparadas, validação e fluxos | Quem quer ver como a decisão foi tomada |
| [`handoff/`](handoff/) | Épicos, histórias, critérios de aceite, trade-off do trimestre e o guia do back-end com os diagramas de sequência | Quem vai construir: produto e desenvolvimento |
| [`api/`](api/) | Contrato da API: documentação, Swagger, OpenAPI, collection e plano de migração | Quem vai integrar: back-end e canais |
| [`assets/diagramas/`](assets/diagramas/) | Diagramas da entrega: BPMN, máquina de estados, arquitetura em camadas, ondas e roadmap de 13 semanas | Quem quer ver o desenho sem abrir os documentos |

**Três caminhos de leitura**

- **Rápido:** abra a entrega e leia a seção "Decisão em uma página".
- **Completo:** siga `descoberta/` → `solucao/` → `handoff/` → `api/`.
- **Técnico:** comece por [`handoff/epicos-historias.md`](handoff/epicos-historias.md) e [`api/documentacao-tecnica-api.md`](api/documentacao-tecnica-api.md); os [diagramas de sequência](handoff/documentos-backend.md#3-diagramas-de-sequência-do-case) mostram o fluxo ponta a ponta para o back-end.

## Antes de usar

- Nomes, metas, feedbacks e APIs fazem parte do enunciado do case; o sistema é fictício.
- Onde o case não traz um dado, o material marca a lacuna como hipótese ou parâmetro a validar, com responsável, em vez de inventar número, prazo ou regra.
- A solução não altera regras de carência, liquidez ou liquidação. O foco é tornar estado, valores, datas, elegibilidade e motivos de bloqueio visíveis para o cooperado.
- Os arquivos originais do case (enunciado, relatos, sugestões, documentação das APIs e tabelas do banco) não ficam neste repositório. As análises citam o conteúdo de cada um onde ele é usado.
