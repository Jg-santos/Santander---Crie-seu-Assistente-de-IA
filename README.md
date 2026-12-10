# 🚀 Arquiteto de Execução — Assistente de Planejamento com IA + Notion

> **Projeto Final da Trilha de Planejamento com IA (DIO)**  
> Documentação completa de um assistente reutilizável que transforma qualquer objetivo (estudo, carreira ou negócio) em um plano executável no **Notion**, guiado por habilidades estruturadas no **ChatGPT**.

---

## 📌 Sumário

- [1. Finalidade do Assistente e Diferencial](#-1-finalidade-do-assistente-e-diferencial)
- [2. Ferramentas e Recursos Utilizados](#-2-ferramentas-e-recursos-utilizados)
- [3. Estrutura do Planner no Notion](#-3-estrutura-do-planner-no-notion)
- [4. Habilidades do Assistente com IA](#-4-habilidades-do-assistente-com-ia)
- [5. Demonstração Prática (Dados Fictícios)](#-5-demonstração-prática-dados-fictícios)
- [6. Como Replicar este Assistente](#-6-como-replicar-este-assistente)
- [7. Estrutura do Repositório](#-7-estrutura-do-repositório)

---

## 🎯 1. Finalidade do Assistente e Diferencial

### O problema que ele resolve
Muitos planejamentos falham por três motivos recorrentes:
1. **Objetivos vagos:** metas amplas demais (ex.: *"estudar tecnologia"*) sem critério claro de conclusão.
2. **Desconexão com a agenda real:** planos otimistas que ignoram horário de trabalho, variações de energia e imprevistos.
3. **Abandono após a primeira falha:** quando surge um obstáculo inesperado, não existe plano alternativo e o ciclo inteiro é abandonado.

O **Arquiteto de Execução** resolve esse ciclo convertendo qualquer objetivo em um fluxo contínuo de **clareza → ação → agenda → proteção → revisão**.

### Diferencial em relação à trilha
Além dos quatro pilares fundamentais ensinados na trilha (**Plano de Ação**, **Rotina**, **Obstáculos** e **Acompanhamento**), este projeto aplica um método integrado em quatro camadas:

| Camada do Método | Aplicação Prática no Assistente |
| :--- | :--- |
| **Framework SMART** | Impede objetivos vagos ao exigir métrica de sucesso, prazo realista e diagnóstico de viabilidade em horas. |
| **Time Blocking + Buffer** | Aloca tarefas conforme o nível de energia (`Alta`, `Média`, `Baixa`) e reserva um **bloco semanal de margem (Buffer)** para absorver atrasos sem efeito dominó. |
| **Contingência `If-Then` (Se-Então)** | Transforma obstáculos previsíveis em micro-ações mínimas de 15–20 minutos para preservar o hábito em dias difíceis. |
| **Saída Notion-Ready** | Todas as respostas da IA são geradas em **tabelas Markdown** com as colunas exatas das bases do Notion, prontas para copiar e colar. |

---

## 🛠️ 2. Ferramentas e Recursos Utilizados

| Ferramenta | Recursos Aplicados | Por que foi escolhida |
| :--- | :--- | :--- |
| **Notion** | Bases de dados relacionais (`Relation`), agregações (`Rollup`), visualizações múltiplas (`Board/Kanban`, `Table`), `Linked Views` no Dashboard e `Callouts`. | Centraliza os 4 pilares em um único painel dinâmico, conectando cada tarefa do plano diretamente aos blocos da rotina e ao progresso percentual do objetivo. |
| **ChatGPT (GPT Personalizado / Prompts)** | **Custom Instructions / System Prompt** com regras de metodologia, comandos rápidos (`/esclarecer`, `/plano`, `/rotina`, `/obstaculos`, `/revisar`) e formatação estruturada em Markdown. | Permite transformar o assistente em um especialista reutilizável que segue sempre o mesmo método, sem precisar reexplicar o sistema do zero a cada novo objetivo. |

---

## 🗂️ 3. Estrutura do Planner no Notion

O Planner é composto por **5 bases de dados conectadas** que sustentam os 4 pilares do desafio:

```mermaid
flowchart TD
    OBJ["🎯 Objetivos (SMART)"] --> PA["📋 Plano de Ação (Pilar 1)"]
    OBJ --> OBS["🧱 Obstáculos & Contingência (Pilar 3)"]
    OBJ --> ACOMP["📊 Acompanhamento (Pilar 4)"]
    PA --> ROT["🗓️ Rotina - Time Blocking (Pilar 2)"]
    ACOMP -. "Recalibração semanal" .-> PA
    ACOMP -. "Ajuste de blocos" .-> ROT
```

### Resumo das Bases de Dados e Principais Propriedades

1. **`🎯 Objetivos (SMART)`** — *Ponto de entrada estratégico*
   - **Propriedades-chave:** `Objetivo` (Title), `Categoria` (Select), `Declaração SMART` (Text), `Indicador de Sucesso` (Text), `Prazo Final` (Date), `Status` (Status), `Progresso (%)` (Rollup automático calculado pelas tarefas concluídas).
2. **`📋 Plano de Ação`** — *Pilar 1: Decomposição em entregas executáveis*
   - **Propriedades-chave:** `Tarefa / Entrega` (Title), `Objetivo` (Relation), `Fase / Marco` (Select), `Prioridade` (P1/P2/P3), `Esforço Estimado (min)` (Number), `Semana Alvo` (Select), `Status` (Status).
3. **`🗓️ Rotina (Time Blocking)`** — *Pilar 2: Encaixe realista na semana*
   - **Propriedades-chave:** `Bloco de Foco` (Title), `Dia da Semana` (Select), `Horário` (Text), `Duração (min)` (Number), `Nível de Energia` (`Alta` / `Média` / `Baixa`), `Tipo de Bloco` (`Execução Profunda`, `Prática`, `Revisão`, `Buffer`), `Tarefa Alocada` (Relation), `Executado?` (Checkbox).
4. **`🧱 Obstáculos & Contingência (If-Then)`** — *Pilar 3: Escudo anti-sabotagem*
   - **Propriedades-chave:** `Obstáculo` (Title), `Objetivo` (Relation), `Categoria do Risco` (Select), `Probabilidade` (Select), `Gatilho (SE...)` (Text), `Plano de Ação Alternativo (ENTÃO...)` (Text), `Ocorrências` (Number).
5. **`📊 Acompanhamento`** — *Pilar 4: Ciclo de revisão e ajuste de rota*
   - **Propriedades-chave:** `Ciclo / Semana` (Title), `Data da Revisão` (Date), `Objetivo` (Relation), `Blocos Cumpridos (%)` (Number), `Tarefas Concluídas` (Number), `O que funcionou` (Text), `Gargalos enfrentados` (Text), `Decisão de Ajuste (IA)` (Text), `Status da Rota` (`No Prazo`, `Atenção`, `Atrasado`).

📖 **Documentação completa de montagem, propriedades e views:** [`docs/planner-notion.md`](docs/planner-notion.md)

---

## 🧠 4. Habilidades do Assistente com IA

O assistente foi ensinado por meio de **5 habilidades modulares**, acionáveis diretamente por comandos no ChatGPT:

| Comando | Habilidade | Descrição | Funcionalidade Principal |
| :--- | :--- | :--- | :--- |
| `/esclarecer` | **Esclarecer e Registrar o Objetivo** | Converte uma ideia vaga em objetivo SMART. | Faz até 4 perguntas de contexto, valida viabilidade em horas e gera o registro pronto para `Objetivos (SMART)`. |
| `/plano` | **Transformar Objetivo em Plano de Ação** | Quebra o objetivo em fases e entregas menores. | Organiza em marcos (`Fase 1` a `4`), define prioridades (`P1`–`P3`) e estima duração para a base `Plano de Ação`. |
| `/rotina` | **Adaptar o Plano à Rotina** | Encaixa o plano nos horários livres reais. | Aplica **Time Blocking** por nível de energia e reserva bloco **Buffer** semanal para a base `Rotina`. |
| `/obstaculos` | **Antecipar Obstáculos e Alternativas** | Mapeia riscos antes da execução começar. | Cria protocolos **`SE... ENTÃO...`** de 15–20 min para manter constância em dias difíceis na base `Obstáculos`. |
| `/revisar` | **Revisar Progresso e Recalibrar Rota** | Analisa execução semanal e ajusta a carga. | Calcula taxa de cumprimento, classifica status da rota e propõe ajustes concretos para a base `Acompanhamento`. |

📖 **System Prompt completo e código de todas as habilidades:** [`skills/habilidades-ia.md`](skills/habilidades-ia.md)

---

## 🧪 5. Demonstração Prática (Dados Fictícios)

> ⚠️ **Nota de privacidade:** Os dados abaixo pertencem a uma persona **100% fictícia**, sem qualquer informação pessoal ou confidencial.

### Cenário do Estudo de Caso
- **Persona fictícia:** *Rafael Mendes* (Analista de Suporte N1, com 8h/semana disponíveis para estudar).
- **Objetivo inicial:** *"Quero estudar cibersegurança e tirar a certificação CompTIA Security+ (SY0-701) em breve."*

### Resumo do Fluxo Executado com a IA

1. **Após `/esclarecer` (SMART):**
   - **Objetivo registrado:** Estudar os 5 domínios do edital SY0-701 com 8h/semana por 12 semanas, atingindo média `>= 82%` em 3 simulados cronometrados antes do exame (prazo: 12 semanas; carga disponível: 96h; carga estimada: 78h).
2. **Após `/plano` (Plano de Ação):**
   - A IA estruturou **16 entregas** distribuídas em 4 fases (*Base → Prática → Consolidação → Entrega*) ao longo das Semanas 01 a 12.
3. **Após `/rotina` (Time Blocking da Semana 01):**
   - Blocos pesados alocados pela manhã (`07:00–08:30`, energia `Alta`); revisão de flashcards na quinta à noite (`20:00–21:00`, energia `Média`); prática no sábado (`09:00–11:00`) + **1h de Buffer (`11:00–12:00`)**; domingo reservado para descanso.
4. **Após `/obstaculos` (Protocolo `If-Then`):**
   - *Exemplo:* **SE** terminar o expediente esgotado às 18h → **ENTÃO** substituir estudo teórico por 15 min de revisão de flashcards no celular, mantendo a constância.
5. **Após `/revisar` (Check-in Realista da Semana 03):**
   - Rafael cumpriu **60% dos blocos** (incidente no trabalho na quarta + cansaço na quinta). A IA classificou a rota como **`Atenção (Ajustar Carga)`**, moveu 120 min pendentes para a semana seguinte usando a margem do Buffer e reajustou a quinta-feira para revisão leve de 30 min.

📖 **Transcrição completa da interação com tabelas preenchidas:** [`examples/demonstracao-ficticia.md`](examples/demonstracao-ficticia.md)

---

## ⚙️ 6. Como Replicar este Assistente

1. **No Notion:** siga o guia em [`docs/planner-notion.md`](docs/planner-notion.md) para criar as 5 bases de dados relacionais e montar o Dashboard com as 4 visualizações vinculadas.
2. **No ChatGPT:** crie um **GPT Personalizado** (ou cole em *Custom Instructions* / chat inicial) utilizando o **System Prompt** e as **5 Habilidades** disponíveis em [`skills/habilidades-ia.md`](skills/habilidades-ia.md).
3. **Execução:** envie `/esclarecer` com o seu objetivo, avance para `/plano`, `/rotina` e `/obstaculos`, cole as tabelas geradas no Notion e faça seu check-in semanal com `/revisar`.

---

## 📁 7. Estrutura do Repositório

```text
projeto DIO IA/
├── README.md                          # Documentação principal do projeto (entrega DIO)
├── SUMMARY.md                         # Índice de navegação compatível com GitBook
├── docs/
│   └── planner-notion.md              # Arquitetura completa do Planner no Notion
├── skills/
│   └── habilidades-ia.md              # System Prompt e prompts das 5 habilidades
└── examples/
    └── demonstracao-ficticia.md       # Estudo de caso completo com dados fictícios
```
