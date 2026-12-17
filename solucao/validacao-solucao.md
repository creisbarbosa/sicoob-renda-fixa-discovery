# Validação da solução

> **Antes de ler:** Este documento diz como saber, depois de entregar, se a solução funcionou: o que medir, o que é só hipótese e o que ainda precisa de dado real. Não há metas numéricas porque ainda não existe medição de partida. Termos no [glossário](../entrega/glossario.md).

## Escopo desta etapa

Validar se a **posição confiável e acompanhável de renda fixa**, definida em [`restricoes-solucao-priorizada.md`](restricoes-solucao-priorizada.md), resolve o problema sem criar risco financeiro, operacional ou de conduta.

Este documento não repete a solução. Ele define hipóteses, métricas, método, critérios de decisão e sinais de parada.

---

## 1. Hipóteses

| Hipótese | Se for verdadeira, devemos observar |
|---|---|
| Estado acompanhável reduz invisibilidade | Menos contatos/reclamações do tipo “cadê meu dinheiro” e menor tempo até a operação ficar visível |
| Posição completa reduz incerteza | Cooperado encontra líquido, vencimento e carência sem ajuda |
| Erro semântico reduz bloqueio percebido | Menos erro genérico, mais recuperação ou entendimento do próximo passo |
| Histórico conciliado aumenta confiança | Menos dúvida sobre movimentações e menos atendimento assistido |
| Data freshness conhecido (há quanto tempo o dado foi atualizado) melhora a confiança na posição | Menor idade/defasagem do dado exibido (data age/lag) e menos reclamação por atraso |
| Confiança pós-aplicação sustenta negócio | Mais uso digital bem-sucedido, reaplicação e captação líquida sem piora de guardrails |

---

## 2. Árvore de métricas

```mermaid
flowchart TB
    G["Guardrails<br/>sem divergência financeira,<br/>sem promessa indevida, sem aumento de reclamação grave"]
    J["Sucesso da jornada<br/>entender, acompanhar, resgatar e conferir"]
    N["NPS renda fixa"]
    D["Uso digital bem-sucedido"]
    C["Captação líquida e reaplicação"]

    G --> J
    J --> N
    J --> D
    J --> C

    J --> J1["Tempo até visibilidade acompanhável"]
    J --> J2["Idade da posição exibida"]
    J --> J3["Sucesso em achar líquido, vencimento e carência"]
    J --> J4["Erro genérico e recuperação após erro"]
    J --> J5["Contatos e reclamações por invisibilidade"]
```

Leitura: captação e NPS são resultados posteriores. A validação principal está em guardrails e sucesso da jornada.

---

## 3. Métricas

### 3.1 Guardrails — não podem piorar

| Métrica | Definição | Sinal de alerta |
|---|---|---|
| Divergência financeira | Diferença entre posição exibida, movimentação e saldo conciliado | Qualquer divergência relevante sem explicação |
| Duplicidade | Operação pendente somada à posição final | Saldo duplicado ou resgate indevido |
| Reclamação grave | Reclamação regulatória ou quebra forte de confiança | Aumento no piloto |
| Interpretação errada de estado | Cooperado entende pendente como liquidado | Erro recorrente em teste ou atendimento |
| Líquido incorreto | Líquido exibido diverge do cálculo/efetivado além da tolerância definida | Diferença sem premissa clara |
| Disponibilidade | Erro/latência dos endpoints em pico | Piora após nova consulta/contrato |

### 3.2 Jornada — métricas principais

| Métrica | Como medir |
|---|---|
| Tempo até visibilidade | Da solicitação aceita até aparecer estado acompanhável no canal |
| Tempo até posição final | Da solicitação até posição conciliada e visível |
| Idade/defasagem do dado (data age/lag) | Diferença entre agora e data-base da posição exibida; é a métrica do data freshness |
| Sucesso de consulta | Cooperado encontra líquido, vencimento, carência e histórico sem ajuda |
| Erro genérico | Percentual de falhas sem código semântico acionável |
| Recuperação após erro | Percentual que corrige, aguarda liberação ou conclui após mensagem |
| Abandono | Saída da jornada em aplicar, acompanhar e resgatar |
| Contato evitável | Atendimento por invisibilidade, atraso, carência ou erro não explicado |

### 3.3 Resultado — métricas posteriores

| Métrica | Cuidado de leitura |
|---|---|
| NPS de renda fixa | Comparar com linha de base e amostra semelhante; não atribuir toda variação à solução |
| Uso digital | Medir tarefa concluída, não apenas acesso ao aplicativo |
| Captação líquida | Separar aplicação nova, reaplicação, resgate e efeito de taxa/campanha |
| Reaplicação | Observar retorno após vencimento ou nova aplicação de quem já investiu |
| Resgate por insegurança | Inferir por motivo de contato/reclamação, não apenas pelo resgate em si |

---

## 4. Linha de base

Antes do piloto, medir por produto, canal, cooperativa e horário:

- volume de aplicação, resgate e consulta;
- erro por motivo real, quando existir;
- latência e disponibilidade em pico;
- tempo entre solicitação, liquidação, carga e visibilidade;
- idade da posição exibida;
- contatos e reclamações por tema;
- abandono por etapa;
- NPS, captação líquida e uso digital atuais.

Sem linha de base, qualquer melhora vira opinião.

---

## 5. Método de validação

```mermaid
flowchart LR
    A["Linha de base"] --> B["Teste de compreensão"]
    B --> C["Validação técnica e conciliação"]
    C --> D["Piloto controlado"]
    D --> E{"Guardrails ok?"}
    E -- "Não" --> F["Pausar, corrigir ou reverter"]
    E -- "Sim" --> G{"Jornada melhorou?"}
    G -- "Não" --> H["Ajustar linguagem, estado ou escopo"]
    G -- "Sim" --> I["Expandir gradualmente"]
    I --> J["Medir NPS, digital e captação"]
```

### 5.1 Antes de construir tudo

- Teste de compreensão com cooperados: bruto × líquido, carência, vencimento, estado pendente e erro.
- Revisão de textos com produto, compliance e suporte.
- Conferência de cálculo com exemplos de RDC, LCI e LCA.
- Reconciliação amostral entre `POSICAO`, `MOVIMENTO`, liquidação e conta.
- Teste de contrato de API e máquina de estados.
- Teste de carga em cenário de pico.

### 5.2 Piloto

- Liberar para grupo limitado de cooperativas/cooperados.
- Comparar antes/depois e, se possível, grupo semelhante sem a solução.
- Monitorar diariamente guardrails, erro, data freshness (idade/defasagem do dado), contato e reclamação.
- Coletar verbatins de cooperados e cooperativas.
- Registrar divergências e decisões de pausa/ajuste.

### 5.3 Expansão

- Expandir por ondas apenas se guardrails e jornada melhorarem.
- Manter reversão possível.
- Acompanhar NPS, digital e captação em janela maior, sem confundir efeito de campanha, taxa ou sazonalidade.

---

## 6. Critérios de decisão

| Decisão | Critério |
|---|---|
| **Expandir** | Guardrails estáveis, jornada melhor, contato/reclamação em queda e sem divergência financeira relevante |
| **Ajustar** | Dado correto, mas cooperado não entende estado, líquido ou próximo passo |
| **Pausar** | Divergência, duplicidade, líquido incorreto ou aumento de reclamação grave |
| **Reverter** | Risco financeiro/operacional maior que o benefício observado |
| **Repriorizar** | Jornada melhora, mas captação não responde; avaliar simulador, ticket ou prateleira como próximo gargalo |

Metas numéricas finais devem ser definidas após a linha de base. Inventar percentual antes de medir seria precisão enganosa.

---

## 7. Instrumentação mínima

Eventos e campos necessários:

- solicitação criada, aceita, rejeitada, falhou, liquidada e posição atualizada;
- produto, cooperativa, canal e horário;
- código semântico de erro;
- tempo entre estados;
- data-base e idade da posição exibida;
- consulta a líquido, vencimento, carência e histórico;
- abandono por etapa;
- contato/reclamação vinculado ao tema;
- divergência de conciliação.

Sem instrumentação, não há validação — só percepção.

---

## 8. Riscos de leitura errada

- NPS subir por campanha e não pela solução;
- captação subir por taxa atrativa, escondendo frustração pós-aplicação;
- uso digital subir em tentativas, mas não em tarefas concluídas;
- contato cair porque cooperado desistiu, não porque entendeu;
- piloto em cooperativa mais madura não representar o sistema;
- cache melhorar latência e piorar o data freshness (aumentar a idade/defasagem do dado servido);
- líquido estimado ser lido como valor garantido.

Por isso, métrica de negócio nunca deve ser lida sem guardrail e jornada.

---

## 9. Ligação com as metas do ano

A validação principal é a confiança operacional na jornada (seção 3). Esta seção mostra, de forma explícita, **como essa confiança deveria chegar às três metas** — NPS 90, captação de renda fixa +10% e uso dos canais digitais +25% — e onde a cadeia é frágil. Tudo aqui é **hipótese causal a testar**, não promessa. Nenhum número novo é inventado: limiares numéricos só depois da linha de base (`T05`).

```mermaid
flowchart LR
    S["Solução<br/>estado + posição + erro semântico"] --> J1["Cooperado confirma e entende<br/>o que aconteceu"]
    J1 --> L1["Líder: tarefa concluída sem ajuda<br/>menos contato evitável"]
    J1 --> L2["Líder: sucesso de aplicação<br/>menos abandono por erro"]
    J1 --> L3["Líder: menos resgate por insegurança<br/>mais reaplicação"]
    L1 --> M1["Meta: canais digitais +25%"]
    L1 --> M2["Meta: NPS 90"]
    L2 --> M3["Meta: captação +10%"]
    L3 --> M3
```

### 9.1 Cadeia causal por meta

| Meta | Mecanismo hipotético | Indicador líder (a solução move primeiro) | Indicador de resultado | O que **não** atribuir à solução |
|---|---|---|---|---|
| **Canais digitais +25%** | Parte do uso presencial ou telefônico existe porque o cooperado não confia no que vê no canal; com estado, posição e motivo de erro, ele resolve sozinho | Tarefa concluída sem ajuda (achar líquido, vencimento, carência e histórico); abandono por etapa; contato evitável por tema | Uso digital medido por tarefa concluída, não por acesso | Alta por campanha de adoção ou por mudança de base de usuários |
| **NPS 90** | Detratores por invisibilidade, bloqueio sem motivo e falta de informação diminuem quando o cooperado entende o estado do dinheiro | NPS ou esforço transacional logo após a tarefa (consultar, aplicar, resgatar); comentários de detratores por tema | NPS de renda fixa contra linha de base | Variação por sazonalidade, taxa ou ruído de amostra pequena |
| **Captação +10%** | Efeito **indireto**: menos erro na aplicação converte mais tentativas; mais confiança reduz resgate por insegurança e aumenta reaplicação no vencimento | Sucesso de aplicação (concluídas ÷ tentativas); reaplicação após vencimento; resgate com motivo de insegurança | Captação líquida, separada em aplicação nova, reaplicação e resgate | Captação puxada por taxa, campanha ou prazo; ela pode esconder frustração pós-aplicação |

### 9.2 Limites honestos da ponte

- **A solução não aumenta captação diretamente.** Ela remove barreiras de confiança e erro. Se a meta de captação for a principal, o próximo gargalo provável é o que o case já adiou: comparação e simulador (alternativa 4) e valor mínimo (alternativa 5). A validação deve dizer quando repriorizar (seção 6).
- **NPS 90 é uma meta muito alta** para ser atribuída a uma única capacidade de back-end. A solução ataca causas estruturais de detração; não garante o patamar.
- **Os três indicadores de meta precisam de definição antes do piloto.** O enunciado não diz, por exemplo, se "uso dos canais digitais" é usuário ativo, volume de operações ou fatia das operações feitas no digital, nem qual é a base do NPS.

### 9.3 Regra de decisão sem número inventado

Enquanto não houver linha de base, a decisão de expandir usa **regras de comparação**, não percentuais:

- Um indicador líder só conta como sinal se a diferença contra a linha de base e contra o grupo de comparação superar a **variação normal observada na própria linha de base** (por exemplo, a oscilação semanal típica de contato evitável). Sem essa folga, é ruído.
- A melhora precisa se **sustentar por mais de uma janela de observação** definida no desenho do piloto (`T07`), para não confundir pico de lançamento com efeito.
- Indicador de resultado (NPS, captação, digital) só entra na decisão **depois** dos líderes e dos guardrails, e sempre com a leitura de "o que não atribuir" da tabela acima.
- Se os líderes melhoram e os resultados não respondem, a conclusão é **repriorizar**, não declarar sucesso nem fracasso da solução.

### 9.4 Perguntas de definição para fechar com a liderança

1. "Ampliar o uso de canais digitais em 25%" é contagem de usuários ativos, de operações ou fatia do total? Em qual base e janela?
2. O NPS é de renda fixa, de investimentos ou do banco digital como um todo? Relacional ou transacional?
3. A captação de +10% é bruta ou líquida de resgates, e inclui reaplicação?

---

## 10. Conclusão

A solução será considerada validada se o cooperado conseguir **confirmar, entender, acompanhar e movimentar** o investimento com menos ajuda, sem divergência financeira e sem aumento de reclamação.

NPS, canal digital e captação são consequência esperada. A prova principal é confiança operacional na jornada.
