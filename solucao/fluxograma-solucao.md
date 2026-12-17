# Fluxograma da solução

> **Antes de ler:** Este documento mostra, em desenho e em texto, o caminho da solução: do pedido do cooperado até ele ver o resultado. Os desenhos são para ler de cima para baixo. Termos no [glossário](../entrega/glossario.md).

## Escopo desta etapa

Desenhar o fluxo ponta a ponta da **posição confiável e acompanhável de renda fixa**, sem repetir a justificativa da solução nem o plano de validação.

**Premissa de janela (a validar, ver seção 6.1 de [`restricoes-solucao-priorizada.md`](restricoes-solucao-priorizada.md)):** liquidação até as 17h é janela de processamento; cancelamento até as 17:59 só vale se a operação ainda não tiver liquidado, com a corrida resolvida por transição de estado atômica — vence o evento registrado primeiro. Assume-se, até validação, que o cancelamento vale para aplicação e resgate no mesmo ciclo de liquidação.

Referências:

- solução e restrições: [`restricoes-solucao-priorizada.md`](restricoes-solucao-priorizada.md);
- validação: [`validacao-solucao.md`](validacao-solucao.md);
- máquinas de estados: seção 16 de [`restricoes-solucao-priorizada.md`](restricoes-solucao-priorizada.md).

---

## 1. Fluxo principal

### 1.1 Em BPMN 2.0: aplicar ou resgatar, em 15 passos

Duas piscinas (o cooperado e a plataforma Sicoob), com quatro raias na plataforma: canal digital, API v2, sistema central e liquidação, suporte e cooperativa. Linha contínua é o fluxo do processo; linha tracejada é mensagem entre as piscinas. Os 15 passos seguem a numeração das fases (escolher e conferir, pedir e registrar, acompanhar, liquidar e conferir). O Plano B (registrar na API com fase mínima, se o sistema central não puder avisar o estado) aparece como subprocesso de evento, com borda pontilhada. O evento na borda da tarefa 11 é o pedido de cancelamento, possível até 17:59: se o pedido ainda não liquidou, é cancelado antes da liquidação; se já liquidou, o cancelamento é recusado, com motivo, e o caminho é o resgate conforme a regra do produto. No passo 5 a mensagem de volta chega ao passo 3, e o passo 8 tem quatro saídas (aceitou, recusou, falhou com nova tentativa segura e falhou sem nova tentativa segura).

![Fluxo BPMN 2.0 de aplicar ou resgatar, em 15 passos](../assets/diagramas/fluxo-bpmn-aplicar-resgatar.svg)

A versão navegável (com zoom) está na [entrega em HTML](../entrega/entrega-case.html), tarefa 5. O fluxo abaixo, em Mermaid, é a versão em texto do mesmo caminho.

### 1.2 Em Mermaid (versão em texto)

```mermaid
flowchart TB
    subgraph COOPERADO["Cooperado"]
        A["Abre investimentos"]
        B{"O que quer fazer?"}
        C["Entender e comparar"]
        D["Aplicar"]
        E["Acompanhar posição"]
        F["Resgatar"]
        G["Conferir histórico"]
    end

    subgraph CANAL["Canal digital"]
        H["Mostra produto, risco, custo,<br/>carência, liquidez e mínimo"]
        I["Pré-valida valor, saldo,<br/>janela e elegibilidade"]
        J["Mostra bruto, líquido, impostos,<br/>vencimento, carência e data-base"]
        K["Mostra elegibilidade ou<br/>data de liberação"]
        L["Mostra movimentações<br/>com status e líquido"]
    end

    subgraph BACKEND["Back-end"]
        M["Contrato de produto e posição"]
        N["Estado da operação<br/>+ erro semântico"]
        O["Modelo canônico<br/>posição, histórico e regras"]
        P["Liquidação e conciliação"]
    end

    A --> B
    B --> C --> H --> M
    B --> D --> I --> N
    B --> E --> J --> O
    B --> F --> K --> N
    B --> G --> L --> O
    N --> P --> O
    O --> J
    O --> L
```

Leitura: o canal só consegue ser claro se o back-end entregar produto, posição, estado, regra e histórico com a mesma verdade operacional.

---

### 1.3 Visão consolidada: aplicar ou resgatar em 15 passos

O mesmo fluxo, lido por fase e por responsável. Os passos são os mesmos para aplicar e resgatar; a única diferença está no passo 4, em que o resgate também confere a carência. A linha de visibilidade separa o que o cooperado vê (passos 1 a 3, 5, 6 e 9 a 11, 14) do que acontece por trás do aplicativo (passos 7, 8, 12, 13 e 15 para suporte).

| Passo | Fase | Responsável | O que acontece | Próximo passo |
|---|---|---|---|---|
| 1 | Escolher e conferir | Cooperado | Escolhe a operação: RDC, LCI ou LCA; aplicar ou resgatar | 2 |
| 2 | Escolher e conferir | Canal digital | Mostra as regras: mínimo, carência, vencimento, liquidez, custo e risco | 3 |
| 3 | Escolher e conferir | Cooperado | Informa o valor; o canal pede a conferência antes de confirmar | 4 |
| 4 | Escolher e conferir | API v2 | **Decisão:** a conferência aprovou? Valor, saldo, janela de operação e elegibilidade (no resgate, carência) | Sim: 6 · Não: 5 |
| 5 | Escolher e conferir | Canal digital | Explica o motivo e o próximo passo | Volta ao 3 (o cooperado refaz a partir do passo 3) |
| 6 | Pedir e registrar | Cooperado | Confirma a operação | 7 |
| 7 | Pedir e registrar | API v2 | Registra o pedido uma única vez; enviar de novo não duplica (idempotência) | 8 |
| 8 | Pedir e registrar | Sistema central e liquidação | **Decisão:** o sistema central aceitou? | Aceitou: 10 · Recusou: 9 · Falhou com nova tentativa segura: volta ao 7 · Falhou sem nova tentativa segura: 9 |
| 9 | Pedir e registrar | Canal digital | Mostra o motivo da recusa, o próximo passo e o número de rastreio para o suporte | Fim do caminho de erro |
| 10 | Acompanhar | Canal digital | Mostra "Aguardando liquidação": o pedido aparece na hora, antes da posição final | 11 |
| 11 | Acompanhar | Cooperado | Acompanha a fase, com previsão e linha do tempo; pode cancelar até 17:59 se ainda não liquidou (no desenho, evento na borda da tarefa) | Sem cancelar: 12 · Cancelou antes da liquidação: fim, com efeito no saldo e registro na linha do tempo · Já liquidou: cancelamento recusado com motivo (`409 SOLICITACAO_JA_LIQUIDADA`) e caminho pelo resgate conforme a regra do produto |
| 12 | Liquidar e conferir | Sistema central e liquidação | Liquida até as 17h, ou na próxima janela | 13 |
| 13 | Liquidar e conferir | API v2 | **Decisão:** concilia posição e histórico (a liquidação bate com a posição?) | Conferiu: 14 · Divergiu: 15 |
| 14 | Liquidar e conferir | Canal digital | Mostra a posição atualizada: bruto, líquido, impostos, datas e data-base | Fim |
| 15 | Liquidar e conferir | Suporte e cooperativa | Vê a mesma linha do tempo; a divergência fica visível e rastreada, e nada é exibido como certo | Tratar a divergência |

Os fluxos por situação (aplicação, acompanhamento, resgate e conciliação) continuam nas seções 2 a 5.

---

## 2. Aplicação

```mermaid
flowchart TB
    A["Cooperado escolhe RDC, LCI ou LCA"] --> B["Canal mostra mínimo, carência,<br/>vencimento, liquidez, custo e risco"]
    B --> C["Cooperado informa valor"]
    C --> D{"Pré-validação aprovou?"}
    D -- "Não" --> E["Erro semântico<br/>motivo + próximo passo"]
    E --> C
    D -- "Sim" --> F["Confirma aplicação"]
    F --> G["Solicitação idempotente"]
    G --> H{"Back-end aceitou?"}
    H -- "Rejeitou" --> I["Motivo, próximo passo<br/>e ID de correlação"]
    H -- "Falhou" --> J{"Pode tentar de novo<br/>com segurança?"}
    J -- "Sim" --> G
    J -- "Não" --> I
    H -- "Aceitou" --> K["Operação visível<br/>pendente de liquidação"]
    K --> L{"Quer cancelar e ainda<br/>não liquidou (até 17:59)?"}
    L -- "Sim" --> M["Cancelamento registrado<br/>antes da liquidação"]
    L -- "Não" --> N["Liquidação até as 17h<br/>ou próxima janela"]
    N --> O{"Liquidou e conciliou?"}
    O -- "Não" --> P["Estado de falha/divergência<br/>suporte com mesma linha do tempo"]
    O -- "Sim" --> Q["Posição ativa<br/>bruto, líquido, datas e data-base"]
```

Ponto decisivo: a aplicação aparece como pendente assim que é aceita. Ela não fica invisível até a carga da posição. Na janela das 17:00 às 17:59, quem decide é o estado, não o relógio: aplicou às 16h50 e cancelou às 17h30 — se ainda não liquidou, cancela; se já liquidou, o cancelamento é recusado com motivo, o dinheiro está investido pendente de posição e a saída é o resgate conforme a regra do produto.

---

## 3. Acompanhamento

```mermaid
flowchart TB
    A["Cooperado abre posição"] --> B{"Existe operação pendente?"}
    B -- "Sim" --> C["Mostra estado, previsão<br/>e linha do tempo"]
    B -- "Não" --> D["Mostra posição consolidada"]
    C --> D
    D --> E["Detalhe por operação/lote"]
    E --> F["Bruto, juros, IR/IOF,<br/>líquido estimado e rentabilidade"]
    E --> G["Vencimento, fim de carência<br/>e elegibilidade"]
    E --> H["Data-base e idade do dado"]
    F --> I{"Quer conferir histórico?"}
    G --> I
    H --> I
    I -- "Sim" --> J["Histórico consolidado<br/>filtros, status e líquido"]
    I -- "Não" --> K["Fim da consulta"]
    J --> K
```

Ponto decisivo: consolidado não esconde lote. Se uma parte pode resgatar e outra está em carência, isso precisa ficar visível.

---

## 4. Resgate

```mermaid
flowchart TB
    A["Cooperado escolhe operação"] --> B{"Está elegível?"}
    B -- "Não" --> C["Mostra motivo, fim da carência<br/>e data de liberação"]
    C --> D["Não promete liquidez<br/>fora da regra"]
    B -- "Sim" --> E["Mostra bruto, impostos<br/>e líquido estimado"]
    E --> F["Cooperado confirma valor"]
    F --> G["Pré-validação e solicitação idempotente"]
    G --> H{"Back-end aceitou?"}
    H -- "Rejeitou" --> I["Motivo + próximo passo"]
    H -- "Falhou" --> J{"Retry seguro?"}
    J -- "Sim" --> G
    J -- "Não" --> I
    H -- "Aceitou" --> K["Resgate visível<br/>pendente de liquidação"]
    K --> L{"Quer cancelar e ainda<br/>não liquidou (até 17:59)?"}
    L -- "Sim" --> P["Cancelamento registrado<br/>antes da liquidação"]
    L -- "Não" --> M["Liquidação até as 17h<br/>ou próxima janela"]
    M --> N{"Liquidou e conciliou?"}
    N -- "Não" --> O["Falha/divergência<br/>suporte com ID de correlação"]
    N -- "Sim" --> Q["Valor efetivado e histórico atualizado"]
```

Ponto decisivo: separar **não elegível**, **pendente de liquidação** e **falhou**. Hoje essas situações podem parecer o mesmo bloqueio.

---

## 5. Back-end e conciliação

```mermaid
sequenceDiagram
    actor Cooperado
    participant Canal
    participant API as APIs
    participant Core as Core/Liquidação
    participant Modelo as Modelo canônico

    Cooperado->>Canal: Aplica, consulta ou resgata
    Canal->>API: Solicitação/consulta autenticada
    API->>Core: Valida regra, saldo, carência e janela
    Core-->>API: Aceite, rejeição ou falha com motivo
    API->>Modelo: Registra estado e correlação
    API-->>Canal: Estado, previsão, erro semântico ou posição
    Canal-->>Cooperado: Informação compreensível
    Core-->>API: Evento de liquidação/cancelamento/falha
    API->>Modelo: Atualiza estado e concilia posição/histórico
    Modelo-->>API: Posição com data-base
    API-->>Canal: Estado final e histórico
```

Regras do fluxo:

- solicitação repetida não duplica operação;
- estado pendente não vira saldo final;
- posição exibida sempre tem data-base;
- divergência gera estado visível e trilha para suporte;
- cache não pode esconder operação recém-aceita nem servir dado sem data freshness conhecido — isto é, sem data-base e idade/defasagem do dado (data age/lag) conhecidas.

---

## 6. Exceções que o fluxo precisa cobrir

| Exceção | Comportamento esperado |
|---|---|
| Fora da janela/fim de semana | Mostrar próxima janela e previsão |
| Saldo insuficiente | Mostrar motivo e alternativa segura |
| Abaixo do mínimo | Mostrar mínimo e valor faltante |
| Em carência | Mostrar fim da carência e data de liberação |
| Produto indisponível | Explicar indisponibilidade sem recomendação indevida |
| Timeout | Retry idempotente ou estado consultável |
| Falha de carga | Manter estado acompanhável e alertar operação |
| Divergência de conciliação | Não exibir número como certo; registrar e escalar |
| Cache desatualizado | Mostrar data-base e idade/defasagem do dado, ou buscar dado mais atual |
| Cancelamento após a liquidação (ex.: 17h30, já liquidado) | Recusar com motivo semântico, mostrar estado liquidado/posição e caminho de resgate conforme a regra |
| Corrida liquidação × cancelamento (17:00–17:59) | Transição de estado atômica decide; o estado expõe `podeCancelar` e o desfecho fica na linha do tempo |
| Cancelamento fora da janela | Mostrar janela, estado atual e próximo passo seguro |

---

## 7. Conclusão

O fluxograma traduz a solução em comportamento observável: **nenhuma operação relevante fica invisível, nenhum bloqueio fica sem motivo e nenhum número importante aparece sem data-base**.
