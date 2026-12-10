# 🧪 Demonstração Prática com Dados Fictícios

> **Aviso de Privacidade:** Todos os dados, nomes, rotinas e registros abaixo são **100% fictícios**, criados exclusivamente para demonstrar o funcionamento completo do assistente de planejamento com IA integrado ao Planner no Notion.

---

## 👤 Cenário Fictício do Estudo de Caso

- **Persona fictícia:** Rafael Mendes, 26 anos, Analista de Suporte Técnico N1.
- **Área do objetivo:** Estudos em Cibersegurança / Transição para Blue Team.
- **Objetivo inicial (ainda vago):** *"Quero estudar cibersegurança e tirar uma certificação ainda este trimestre."*
- **Disponibilidade declarada:** Trabalha em horário comercial (09h às 18h, seg–sex). Possui ~8 horas semanais livres para estudar, com maior foco pela manhã antes do expediente e aos sábados de manhã.

---

## 🔄 Execução Passo a Passo das Habilidades

### 1️⃣ Habilidade `/esclarecer` — Esclarecer e Registrar o Objetivo

**Prompt do Usuário:**
> `/esclarecer` Quero estudar cibersegurança e tirar a certificação CompTIA Security+ (SY0-701) em breve para conseguir migrar do suporte para uma vaga júnior de analista SOC.

**Resposta da IA (Perguntas de Esclarecimento):**
> Para transformar seu desejo em um objetivo SMART executável no Notion, responda rapidamente:
> 1. Qual é o seu nível atual de base em redes e segurança (iniciante, intermediário)?
> 2. Quantas horas líquidas por semana você consegue manter com consistência (mesmo em semanas corridas)?
> 3. Qual seria uma data realista para fazer a prova?
> 4. Como saberemos, de forma objetiva, que você está pronto antes de agendar o exame?

**Resposta do Usuário (Dados Fictícios):**
> 1. Tenho base boa em redes (TCP/IP, DNS, firewall básico do suporte), mas nunca estudei os domínios formais de Security+.
> 2. Consigo garantir 8 horas por semana de segunda a sábado, mantendo o domingo livre.
> 3. Quero fazer a prova em 12 semanas (até 30/06).
> 4. Estar pronto significa atingir pelo menos 82% de acerto em 3 simulados completos cronometrados.

**Saída da IA para a base `🎯 Objetivos (SMART)`:**

> **Diagnóstico de Viabilidade:** Viável. 12 semanas × 8h/semana = **96 horas disponíveis**. Um plano bem estruturado para Security+ (com base prévia em redes) consome ~75–80 horas, deixando cerca de **16 horas de margem de segurança**.

| Objetivo | Categoria | Declaração SMART | Indicador de Sucesso | Prazo Final | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Conquistar Certificação CompTIA Security+ (SY0-701) | Estudos | Estudar os 5 domínios do edital SY0-701 com 8h semanais durante 12 semanas, realizando laboratórios práticos e simulados até atingir >= 82% de média antes da prova oficial. | Aprovação no exame SY0-701 (ou >= 82% em 3 simulados completos como critério de prontidão). | 2026-06-30 | Ativo |

---

### 2️⃣ Habilidade `/plano` — Transformar Objetivo em Plano de Ação

**Prompt do Usuário:**
> `/plano` Agora transforme esse objetivo SMART em um plano de ação dividido por fases e semanas, considerando 8h por semana.

**Saída da IA para a base `📋 Plano de Ação`:**

> **Resumo de Carga:** 16 entregas principais totalizando **78 horas líquidas** (média de 6,5h/semana planejadas + 1,5h/semana de margem para revisão ou imprevistos).

| Tarefa / Entrega | Fase / Marco | Prioridade | Esforço Estimado (min) | Semana Alvo | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Mapear os 5 domínios do edital SY0-701 e configurar flashcards (Anki) | Fase 1 - Base | P1 - Crítica | 90 | Semana 01 | A Fazer |
| Estudar Domínio 1: Conceitos Gerais de Segurança (CIA, Zero Trust, Controles) | Fase 1 - Base | P1 - Crítica | 180 | Semana 01 | A Fazer |
| Resumir criptografia aplicada, PKI e gestão de certificados | Fase 1 - Base | P2 - Alta | 120 | Semana 02 | A Fazer |
| Estudar Domínio 2: Ameaças, Vulnerabilidades e Mitigações (Parte 1) | Fase 1 - Base | P1 - Crítica | 240 | Semana 02 | A Fazer |
| Estudar Domínio 2: Engenharia Social, Malwares e Ataques de Rede (Parte 2) | Fase 1 - Base | P1 - Crítica | 240 | Semana 03 | A Fazer |
| Praticar análise de logs e tráfego suspeito em laboratório (Wireshark / SIEM) | Fase 2 - Prática | P1 - Crítica | 180 | Semana 04 | A Fazer |
| Estudar Domínio 3: Arquitetura de Segurança, Cloud e Segmentação | Fase 2 - Prática | P1 - Crítica | 300 | Semana 05 | A Fazer |
| Executar laboratório de hardening de endpoints e regras de firewall | Fase 2 - Prática | P2 - Alta | 180 | Semana 06 | A Fazer |
| Estudar Domínio 4: Operações de Segurança, IAM e Resposta a Incidentes | Fase 2 - Prática | P1 - Crítica | 360 | Semana 07 | A Fazer |
| Resolver bateria de 90 questões focadas nos Domínios 1 a 4 | Fase 2 - Prática | P1 - Crítica | 180 | Semana 08 | A Fazer |
| Estudar Domínio 5: Governança, Gestão de Riscos e Compliance (GRC) | Fase 3 - Consolidação | P2 - Alta | 300 | Semana 09 | A Fazer |
| Aplicar Simulado Completo #1 (cronometrado) e mapear lacunas | Fase 3 - Consolidação | P1 - Crítica | 180 | Semana 10 | A Fazer |
| Revisar tópicos abaixo de 75% de acerto no Simulado #1 | Fase 3 - Consolidação | P1 - Crítica | 240 | Semana 10 | A Fazer |
| Aplicar Simulado Completo #2 e treinar questões baseadas em cenário (PBQs) | Fase 4 - Entrega | P1 - Crítica | 240 | Semana 11 | A Fazer |
| Aplicar Simulado Completo #3 (meta >= 82%) e agendar exame oficial | Fase 4 - Entrega | P1 - Crítica | 180 | Semana 12 | A Fazer |
| Revisão leve de flashcards e descanso pré-prova (48h antes) | Fase 4 - Entrega | P3 - Média | 90 | Semana 12 | A Fazer |

*(Nota: Tarefas acima de 120 min representam entregas agrupadas por tema que serão quebradas em blocos de 60 a 90 min na base de Rotina).*

---

### 3️⃣ Habilidade `/rotina` — Adaptar o Plano à Rotina (Time Blocking)

**Prompt do Usuário:**
> `/rotina` Monte minha grade da Semana 01. Trabalho de segunda a sexta das 09h às 18h. Tenho energia alta entre 07h e 08h30, energia média às terças e quintas à noite (20h–21h) e sábado livre das 09h às 12h. Domingo quero descanso total.

**Saída da IA para a base `🗓️ Rotina (Time Blocking)`:**

| Bloco de Foco | Dia da Semana | Horário | Duração (min) | Nível de Energia | Tipo de Bloco | Tarefa Alocada | Executado? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Foco Manhã #1 | Segunda | 07:00 - 08:30 | 90 | Alta | Execução Profunda | Mapear os 5 domínios do edital SY0-701 e configurar flashcards | [ ] |
| Foco Manhã #2 | Quarta | 07:00 - 08:30 | 90 | Alta | Execução Profunda | Estudar Domínio 1: Conceitos Gerais de Segurança (Parte 1) | [ ] |
| Revisão Noite #1 | Quinta | 20:00 - 21:00 | 60 | Média | Revisão | Criar e revisar 25 flashcards do Domínio 1 | [ ] |
| Foco Manhã #3 | Sexta | 07:00 - 08:30 | 90 | Alta | Execução Profunda | Estudar Domínio 1: Zero Trust e Controles de Segurança (Parte 2) | [ ] |
| Laboratório / Prática | Sábado | 09:00 - 11:00 | 120 | Alta | Prática / Laboratório | Resolver 40 questões comentadas do Domínio 1 | [ ] |
| **Bloco Buffer (Margem)** | Sábado | 11:00 - 12:00 | 60 | Média | Buffer (Margem) | Absorver atrasos da semana ou adiantar leitura da Semana 02 | [ ] |
| Descanso Obrigatório | Domingo | Livre | 0 | — | Descanso | Recuperação cognitiva (sem estudos) | [x] |

---

### 4️⃣ Habilidade `/obstaculos` — Antecipar Obstáculos e Definir Alternativas (`If-Then`)

**Prompt do Usuário:**
> `/obstaculos` Crie meu plano anti-sabotagem considerando que às vezes tenho chamados urgentes no suporte e chego cansado em casa.

**Saída da IA para a base `🧱 Obstáculos & Contingência (If-Then)`:**

| Obstáculo | Categoria do Risco | Probabilidade | Gatilho (SE...) | Plano de Ação Alternativo (ENTÃO...) | Ocorrências |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Exaustão pós-expediente no suporte | Energia/Foco | Alta | **SE** eu terminar o dia esgotado às 18h e sem foco às 20h... | **ENTÃO** cancelo teoria nova e faço apenas 15 min de revisão passiva de flashcards no celular antes de dormir. | 0 |
| Incidente crítico de manhã atrasa o bloco | Tempo/Agenda | Média | **SE** surgir um chamado urgente antes das 08h30 na segunda/quarta/sexta... | **ENTÃO** transfiro imediatamente o conteúdo perdido para o **Bloco Buffer de Sábado (11h–12h)** sem culpa. | 0 |
| Travamento em conteúdo denso (Criptografia/PKI) | Técnico/Conteúdo | Média | **SE** eu passar mais de 25 min sem entender um conceito técnico... | **ENTÃO** anoto a dúvida exata, peço analogia prática para a IA em 5 min e sigo para o próximo tópico para não travar a semana. | 0 |
| Compromisso social inesperado no sábado | Tempo/Agenda | Baixa | **SE** surgir um compromisso inadiável no sábado de manhã... | **ENTÃO** realizo um bloco compacto de 45 min no sábado entre 07h30 e 08h15 e redistribuo o restante na semana seguinte. | 0 |
| Procrastinação por excesso de material | Emocional/Procrastinação | Alta | **SE** eu sentir vontade de comprar outro curso ou trocar de apostila no meio... | **ENTÃO** retorno à regra do Planner: concluir o marco atual antes de avaliar qualquer recurso extra. | 0 |

---

### 5️⃣ Habilidade `/revisar` — Revisar Progresso e Recalibrar Rota (Semana 03)

**Prompt do Usuário (Check-in da Semana 03):**
> `/revisar` Fechei a Semana 03. Cumpri 3 dos 5 blocos planejados (60%). Tive um incidente de rede na quarta de manhã que me impediu de estudar, e na quinta à noite estava exausto demais e só fiz 15 min de flashcards usando o plano Se-Então. Consegui concluir metade do Domínio 2 (Engenharia Social), mas faltou a parte de Malwares e Ataques de Rede (120 min restantes).

**Saída da IA para a base `📊 Acompanhamento`:**

| Ciclo / Semana | Blocos Cumpridos (%) | Tarefas Concluídas | O que funcionou | Gargalos enfrentados | Decisão de Ajuste (IA) | Status da Rota |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Semana 03 - Revisão | 60% | 1 de 2 | Plano Se-Então de quinta evitou quebra total do hábito (15 min de flashcards mantidos). | Incidente de rede na quarta de manhã + fadiga na quinta à noite. | Alocar 120 min pendentes de Malwares/Ataques na segunda e quarta da Semana 04; empurrar Lab de Wireshark para sábado da Semana 04 usando margem do Buffer. | Atenção (Ajustar Carga) |

**Plano de Recalibração Imediato sugerido pela IA:**
1. **Sem sobrecarga:** Não tente compensar as 2h perdidas fazendo maratona no domingo; preserve o descanso.
2. **Reajuste no `Plano de Ação`:** Dividir *"Estudar Domínio 2: Malwares e Ataques de Rede"* em 2 blocos de 60 min na segunda e terça da Semana 04, e mover metade do laboratório de Wireshark para a Semana 05 (onde há folga de 1h30 na carga planejada).
3. **Ajuste preventivo na `Rotina`:** Como quinta à noite teve baixa energia recorrente, transformar definitivamente o bloco de Quinta (20h–21h) em **Revisão Leve / Flashcards (30 min)** em vez de estudo pesado.

---

## ✅ Resultado da Demonstração

Este ciclo mostra na prática que o assistente não apenas gera uma lista estática de tarefas: ele **esclarece o objetivo, dimensiona o esforço, protege a agenda com Time Blocking, previne desistências com planos Se-Então e recalibra a rota com base em dados reais**.
