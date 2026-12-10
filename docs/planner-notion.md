# 🗂️ Estrutura do Planner no Notion

Este documento detalha a arquitetura completa do **Planner de Planejamento Estratégico** no Notion, projetado para integrar os quatro pilares exigidos no desafio (**Plano de Ação**, **Rotina**, **Obstáculos** e **Acompanhamento**) com o método **SMART + Time Blocking + Contingência If-Then**.

---

## 🧭 Visão Geral da Arquitetura

O Planner é organizado a partir de um **Painel Central (Dashboard)** que conecta **5 bases de dados relacionais** no Notion:

```mermaid
flowchart TD
    OBJ["🎯 Objetivos (SMART)"] --> PA["📋 Plano de Ação (Marcos e Tarefas)"]
    OBJ --> OBS["🧱 Obstáculos & Contingência (If-Then)"]
    OBJ --> ACOMP["📊 Acompanhamento (Revisões Semanais)"]
    PA --> ROT["🗓️ Rotina (Blocos de Time Blocking)"]
    OBS -. "Ajuste preventivo" .-> PA
    ACOMP -. "Recalibração de rota" .-> PA
    ACOMP -. "Ajuste de carga horária" .-> ROT
```

> **Por que usar bases relacionais em vez de páginas soltas?**
> As relações (`Relation`) e agregações (`Rollup`) permitem que o progresso das tarefas alimente automaticamente o percentual do objetivo, além de facilitar o uso de prompts com a IA usando blocos estruturados em Markdown/tabelas.

---

## 🗃️ Bases de Dados, Propriedades e Relações

### 1. Base de Dados: `🎯 Objetivos (SMART)`
Centraliza os objetivos de estudo, carreira ou negócio já validados pela habilidade de esclarecimento.

| Propriedade | Tipo | Descrição / Uso |
| :--- | :--- | :--- |
| **Objetivo** | `Title` | Nome claro e direto do objetivo. |
| **Categoria** | `Select` | `Estudos`, `Carreira`, `Negócio`, `Projeto Pessoal`. |
| **Declaração SMART** | `Text` | Texto consolidado (Específico, Mensurável, Atingível, Relevante, Temporal). |
| **Indicador de Sucesso** | `Text` | Como saber objetivamente que o objetivo foi concluído. |
| **Prazo Final** | `Date` | Data-limite definida para conclusão. |
| **Status** | `Status` | `Em Rascunho`, `Ativo`, `Pausado`, `Concluído`. |
| **Ações Vinculadas** | `Relation` | Conecta à base **Plano de Ação**. |
| **Obstáculos Previstos** | `Relation` | Conecta à base **Obstáculos & Contingência**. |
| **Revisões** | `Relation` | Conecta à base **Acompanhamento**. |
| **Progresso (%)** | `Rollup` | Calcula a porcentagem de tarefas com status `Concluído` em **Ações Vinculadas**. |

---

### 2. Base de Dados: `📋 Plano de Ação` (Pilar 1)
Transforma cada objetivo em fases, marcos e micro-tarefas executáveis (entre 30 e 120 minutos cada).

| Propriedade | Tipo | Descrição / Uso |
| :--- | :--- | :--- |
| **Tarefa / Entrega** | `Title` | Ação prática iniciada por verbo no infinitivo (ex.: *"Resolver simulado do Domínio 1"*). |
| **Objetivo** | `Relation` | Vínculo com a base **Objetivos (SMART)**. |
| **Fase / Marco** | `Select` | `Fase 1 - Base`, `Fase 2 - Prática`, `Fase 3 - Consolidação`, `Fase 4 - Entrega`. |
| **Prioridade** | `Select` | `P1 - Crítica`, `P2 - Alta`, `P3 - Média`. |
| **Esforço Estimado (min)** | `Number` | Duração prevista em minutos (ideal: 30, 60 ou 90 min). |
| **Semana Alvo** | `Select` | Ex.: `Semana 01` a `Semana 12`. |
| **Status** | `Status` | `A Fazer`, `Agendado na Rotina`, `Em Andamento`, `Concluído`, `Bloqueado`. |
| **Blocos na Rotina** | `Relation` | Conecta à base **Rotina (Time Blocking)**. |

**Visualizações recomendadas no Notion:**
- **Board (Kanban)** agrupado por `Status` para execução diária.
- **Table** agrupada por `Fase / Marco` para visão estrutural do projeto.

---

### 3. Base de Dados: `🗓️ Rotina (Time Blocking)` (Pilar 2)
Encaixa as tarefas do Plano de Ação dentro da disponibilidade real da semana, respeitando energia e pausas.

| Propriedade | Tipo | Descrição / Uso |
| :--- | :--- | :--- |
| **Bloco de Foco** | `Title` | Nome do bloco (ex.: *"Bloco Manhã - Estudo Ativo"*). |
| **Dia da Semana** | `Select` | `Segunda`, `Terça`, `Quarta`, `Quinta`, `Sexta`, `Sábado`, `Domingo`. |
| **Horário** | `Text` | Janela reservada (ex.: `07:00 - 08:00` ou `20:00 - 21:30`). |
| **Duração (min)** | `Number` | Tempo líquido disponível no bloco. |
| **Nível de Energia** | `Select` | `Alta` (manhã/foco profundo), `Média`, `Baixa` (revisão leve). |
| **Tipo de Bloco** | `Select` | `Execução Profunda`, `Prática / Laboratório`, `Revisão`, `Buffer (Margem)`. |
| **Tarefa Alocada** | `Relation` | Vínculo com **Plano de Ação**. |
| **Executado?** | `Checkbox` | Marcação rápida se o bloco foi cumprido na semana. |

**Diferencial de método:**
- Inclui **blocos de `Buffer (Margem)`** (1 a 2 por semana) para absorver imprevistos sem causar efeito dominó no restante do plano.

**Visualizações recomendadas no Notion:**
- **Board** agrupado por `Dia da Semana` (funciona como grade semanal visual).
- **Table** filtrada por `Executado? = Desmarcado` para acompanhamento rápido.

---

### 4. Base de Dados: `🧱 Obstáculos & Contingência (If-Then)` (Pilar 3)
Mapeia barreiras previsíveis (cansaço, falta de tempo, bloqueio técnico, procrastinação) antes que aconteçam.

| Propriedade | Tipo | Descrição / Uso |
| :--- | :--- | :--- |
| **Obstáculo** | `Title` | Descrição curta do risco ou gargalo. |
| **Objetivo** | `Relation` | Vínculo com **Objetivos (SMART)**. |
| **Categoria do Risco** | `Select` | `Tempo/Agenda`, `Energia/Foco`, `Técnico/Conteúdo`, `Emocional/Procrastinação`. |
| **Probabilidade** | `Select` | `Alta`, `Média`, `Baixa`. |
| **Gatilho (SE...)** | `Text` | Situação concreta que dispara o alerta (ex.: *"Se eu chegar do trabalho após as 20h..."*). |
| **Plano de Ação Alternativo (ENTÃO...)** | `Text` | Ação mínima viável em 15–20 min para não quebrar a constância. |
| **Ocorrências** | `Number` | Quantas vezes o obstáculo ocorreu durante o ciclo. |

**Visualizações recomendadas no Notion:**
- **Gallery** ou **Table** ordenada por `Probabilidade = Alta` para consulta rápida em dias difíceis.

---

### 5. Base de Dados: `📊 Acompanhamento` (Pilar 4)
Registra revisões periódicas (semanais ou quinzenais) que alimentam a IA para recalibrar o plano.

| Propriedade | Tipo | Descrição / Uso |
| :--- | :--- | :--- |
| **Ciclo / Semana** | `Title` | Identificação do check-in (ex.: *"Semana 03 - Revisão"*). |
| **Data da Revisão** | `Date` | Data em que a revisão foi realizada. |
| **Objetivo** | `Relation` | Vínculo com **Objetivos (SMART)**. |
| **Blocos Cumpridos (%)** | `Number` | Percentual de blocos de rotina concluídos na semana. |
| **Tarefas Concluídas** | `Number` | Quantidade de entregas finalizadas no período. |
| **O que funcionou** | `Text` | Aprendizados e acertos da semana. |
| **Gargalos enfrentados** | `Text` | Obstáculos reais que atrapalharam a execução. |
| **Decisão de Ajuste (IA)** | `Text` | Recomendações geradas pela IA na habilidade de revisão. |
| **Status da Rota** | `Select` | `No Prazo`, `Atenção (Ajustar Carga)`, `Atrasado (Repriorizar)`. |

---

## 🛠️ Passo a Passo para Replicar no Notion

1. Crie uma página principal chamada **`Assistente de Planejamento com IA`**.
2. Crie uma seção **Bases de Dados** (pode ficar em um toggle/página auxiliar para manter o painel limpo) e adicione as 5 bases acima com suas propriedades.
3. Configure as **Relações bidirecionais** entre `Objetivos` ↔ `Plano de Ação`, `Plano de Ação` ↔ `Rotina`, `Objetivos` ↔ `Obstáculos` e `Objetivos` ↔ `Acompanhamento`.
4. Na página inicial, crie **4 Linked Views (Visualizações Vinculadas)** em duas colunas ou abas:
   - **Visão Hoje / Esta Semana:** `Rotina` filtrada para o dia/semana atual + `Plano de Ação` em progresso.
   - **Roadmap do Plano:** `Plano de Ação` agrupado por `Fase / Marco`.
   - **Escudo Anti-Sabotagem:** `Obstáculos & Contingência` com cartões `SE... ENTÃO...`.
   - **Diário de Revisão:** `Acompanhamento` ordenado por `Data da Revisão` decrescente.
5. Adicione um **Callout** no topo da página com o link do seu **GPT Personalizado** ou os atalhos de prompt para consultar a IA rapidamente.
