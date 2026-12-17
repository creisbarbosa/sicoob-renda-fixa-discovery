# Glossário — os termos deste case, em português simples

> Proposta para case, com sistema cooperativo fictício (SISCOOP TOP BRASIL). Este glossário explica os termos que aparecem nos documentos, na ordem em que o leitor costuma encontrá-los. Se um termo estiver faltando, ele deve ser explicado no próprio texto onde aparece.

## O produto e o cooperado

| Termo | O que quer dizer |
|---|---|
| **Cooperado** | Cliente da cooperativa. Ele é dono de uma pequena parte dela e usa os serviços como um cliente de banco. |
| **Cooperativa singular** | A cooperativa local, onde o cooperado tem conta. O sistema cooperativo reúne várias delas. |
| **Canal digital** | Onde o cooperado usa o serviço sozinho: aplicativo (mobile) e internet banking. |
| **Renda fixa** | Investimento em que as regras de remuneração são conhecidas na hora da aplicação (por exemplo, "pagar 90% do CDI"). Neste case: RDC, LCI e LCA. |
| **RDC** | Recibo de Depósito Cooperativo: o dinheiro fica emprestado à cooperativa por um prazo e rende juros. |
| **LCI / LCA** | Letra de Crédito Imobiliário / do Agronegócio: títulos que financiam esses setores. Hoje, para pessoa física, não pagam imposto de renda; isso muda para o que for emitido a partir de 01/01/2027 (veja "Lei nº 15.588/2026" abaixo). |
| **CDI** | Taxa de referência do mercado, usada para dizer quanto um investimento rende ("100% do CDI"). |
| **Aplicar / resgatar** | Aplicar é colocar dinheiro no investimento. Resgatar é tirar o dinheiro de volta. |
| **Carência** | Período em que o dinheiro não pode ser retirado. É regra do produto, não defeito. |
| **Liquidez** | Facilidade de transformar o investimento em dinheiro na conta. |
| **Liquidação** | O momento em que a operação é concluída de fato e o dinheiro muda de lugar. No case, a janela é até as 17h. |
| **Valor bruto / líquido** | Bruto é o valor antes dos descontos. Líquido é o que sobra depois dos impostos. O cooperado quer saber o líquido. |
| **IR / IOF** | Imposto de renda e imposto sobre operações financeiras, que descontam do rendimento. |
| **Lote** | Cada aplicação feita em uma data. Um mesmo cooperado pode ter vários lotes, cada um com a sua carência, vencimento e imposto. |
| **FGCoop** | Fundo que garante parte do dinheiro dos cooperados se a cooperativa tiver problemas, até um limite. |
| **Lei nº 15.588/2026** | Lei sancionada em 15/12/2026 que muda o IR de LCI, LCA e títulos parecidos emitidos a partir de 01/01/2027; o emitido até 31/12/2026 não muda. Falta a regulamentação; exibir a alíquota nova como confirmada é item de backlog, e até lá o líquido é estimativa. |

## O problema e as metas

| Termo | O que quer dizer |
|---|---|
| **NPS** | Nota que mede o quanto os clientes recomendariam o serviço a outras pessoas (vai de −100 a 100). A meta do case é NPS 90 na experiência digital. |
| **Feedback** | Relato de um cooperado sobre o que deu errado ou o que ele quer. Foram analisados 26. |
| **Sugestão de cooperativa** | Pedido que veio das cooperativas. Foram analisadas 11. |
| **Denominador** | O total de onde a amostra veio. Sem saber quantos cooperados existem, não dá para dizer quão comum é um problema, só que ele existe. |
| **Problema raiz** | A causa de fundo, não o sintoma. "O app é ruim" é sintoma; "o dado existe no banco, mas o app não o mostra" é causa. |
| **Mecanismo** | A maneira como a causa produz a dor (por exemplo, dado que existe mas não é mostrado). |
| **Data-base** | A data e hora a que um número se refere. "Saldo de R$ 1.000, data-base 14/12 às 10h28" diz até quando aquele valor é válido. |
| **Data freshness** | Há quanto tempo o dado foi atualizado. Dado velho sem aviso engana o cooperado. |
| **D0 / D1** | D0 é atualização no mesmo dia. D1 é no dia seguinte. Hoje a carga de saldo é D1. |

## A solução

| Termo | O que quer dizer |
|---|---|
| **Back-end** | A parte do sistema que o cooperado não vê: bancos de dados, regras e serviços. O app só mostra o que o back-end entrega. |
| **API** | Forma padronizada de o app pedir informação ao back-end ("me mostre a posição desta conta"). |
| **Posição** | Retrato do que o cooperado tem investido naquele momento. |
| **Estado da operação** | Em que fase está um pedido: solicitado, em validação, aguardando liquidação, concluído, rejeitado, falhou ou cancelado. |
| **Núcleo** | A parte da solução que não pode ser cortada em nenhum cenário: acompanhar o pedido, mostrar a posição completa com data-base e explicar os erros. |
| **Incremento** | Melhoria que vem depois do núcleo, só se houver capacidade (por exemplo, comparador de títulos e histórico refinado). |
| **Erro semântico** | Erro que diz o motivo e o que fazer ("seu investimento está em carência até 06/01/2027"). O oposto é o erro genérico, que só diz "tente novamente". |
| **Cache** | Guardar uma resposta pronta para o app abrir mais rápido. O risco é mostrar um dado velho como se fosse novo. |
| **Conciliação** | Conferir se os registros (posição, movimentações e pedidos) contam a mesma história e corrigir quando não contam. |
| **Idempotência** | Garantia de que repetir o mesmo pedido (por exemplo, por falha de conexão) não duplica a operação. |
| **Suitability** | Avaliar se um produto serve ao perfil do cliente antes de recomendá-lo. |

## Como o trabalho foi organizado

| Termo | O que quer dizer |
|---|---|
| **Guardrail (proteção)** | Proteção que nenhuma melhoria pode quebrar (por exemplo, nenhum valor errado, nenhuma operação duplicada). Primeiro garantimos os guardrails, depois comemoramos as metas. |
| **Trade-off** | Escolha em que ganhar uma coisa significa abrir mão de outra. O trimestre já está cheio, então tudo o que entra tira algo. |
| **Backlog** | Lista de trabalhos planejados para a equipe. |
| **Épico / história de usuário** | Épico é um grande resultado (como "acompanhar o investimento"). História é uma parte dele, escrita do ponto de vista de quem usa ("Como cooperado, quero... para..."). |
| **Critério de aceite** | Condição que precisa ser verdadeira para a história ser considerada pronta, escrita como "Dado... quando... então...". São 61 no total. |
| **DoR / DoD** | Definition of Ready: o que precisa estar resolvido para começar um trabalho. Definition of Done: o que precisa estar verdadeiro para dizer que acabou. |
| **Onda** | Etapa da entrega ao longo do trimestre. Cada onda só começa quando a anterior cumpre o seu critério de saída. |
| **Piloto** | Teste em escala pequena, com um grupo controlado, antes de liberar para todos. |
| **Linha de base** | A medida de hoje, antes da mudança. Sem ela não dá para saber se melhorou. Por isso este case não promete metas numéricas antes de medi-la. |
| **TBD bloqueante** | Ponto ainda em aberto que impede avançar até alguém com dono confirmar. |
| **P01–P17 e T01–T08** | Códigos usados no case: P é parâmetro a confirmar (por exemplo, P17 é a regra tributária por data de emissão); T é algo que depende de confirmação das áreas (por exemplo, T02 é a capacidade real do trimestre). Cada um tem um dono. |
| **GMUD** | Gestão de Mudanças: aprovação formal, com risco, data e plano de volta atrás, antes de alterar algo em produção. |
| **OpenAPI / Swagger** | Formas de descrever uma API de modo que pessoas e programas a leiam. O Swagger é a versão navegável. |
| **Premissa** | Algo que adotamos como verdadeiro para seguir, mas que precisa ser confirmado. Sempre vem marcado como premissa. |
| **Capacidade reservada** | Parte do tempo do time guardada para a auditoria externa de renda variável. Não é usada para outras entregas. |
| **Escopo opcional** | Itens extras que podem ser cortados se faltar tempo, sem prejudicar o escopo mínimo. |
| **Escopo mínimo** | O que não sai em nenhum cenário de capacidade: acompanhar a fase do pedido, mostrar a posição completa com data-base e explicar o erro com motivo. |
| **Tamanho P/M/G** | Pequeno, médio ou grande: ordem de grandeza relativa entre os itens do trimestre, sem horas nem pontos. G não é o dobro de M. |
| **Plano B (fallback)** | Caminho alternativo combinado de antemão, usado se uma dependência não chegar. Neste case: registrar o pedido na própria API se o sistema central não informar os eventos a tempo. |
| **Feature flag** | Chave liga/desliga que ativa uma função para um grupo pequeno e permite desligar se algo der errado. |
| **Raia (fluxo por responsável)** | Faixa horizontal de um fluxo que mostra o que cada responsável faz (cooperado, canal, API, sistema central, suporte). |
| **Linha de visibilidade** | No fluxo, a linha que separa o que o cooperado vê do que acontece por trás do aplicativo. |
| **Grupo de causas** | Conjunto de causas parecidas que agrupamos por interpretação nossa, para ver onde as dores se concentram. |
| **Ordem de prioridade estrita** | Regra de decisão em que o critério mais importante vence sempre; só se olha o seguinte em caso de empate. Funciona como a ordem alfabética num dicionário. |
