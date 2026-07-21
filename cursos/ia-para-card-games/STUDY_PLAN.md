# Plano de Estudo: IA para Card Games

**Criado em:** 2026-07-21  
**Nível do estudante:** Iniciante  
**Profundidade do conteúdo:** Núcleo  
**Meta final:** Estudo e projeto profissional — implementar CPU inteligível e testável para card game com API de serviço e cliente Unity

---

## Visão Geral

Este plano guia um estudante iniciante desde os fundamentos de IA para jogos até a arquitetura e integração de uma CPU em um card game real. O currículo cobre representação de estado, validação de jogadas, técnicas de decisão (regras, utility, busca), incerteza, perfis de dificuldade, testes automatizados e integração API ↔ Unity. Ao final, o estudante será capaz de projetar, implementar e balancear uma IA de card game no serviço backend, consumida pelo cliente Unity.

---

## Pré-requisitos

- Conhecimento básico de programação (variáveis, funções, estruturas de dados)
- Familiaridade com conceitos de jogos digitais (turnos, recursos, cartas)
- Card game em desenvolvimento com API de serviço e cliente Unity já existentes
- Compreensão básica de HTTP/REST para integração serviço ↔ cliente
- Noções de C# (Unity) e da linguagem do backend da API — desejável, mas não obrigatório para o plano teórico

---

## Estrutura dos Tópicos

### Tópico 1: Fundamentos de IA para jogos

**Explicação:** Entender os paradigmas de IA (regras, busca, planejamento e aprendizado) e quando cada um faz sentido em card games.

**Importância:** Crítica

**Aulas:**
1. Paradigmas de IA em jogos — Identificar qual paradigma se aplica a cada tipo de decisão no jogo
2. Escolhendo a abordagem certa — Escolher entre regras, utility, busca ou RL para um problema concreto do card game

---

### Tópico 2: Representação do estado e validação de jogadas

**Explicação:** Modelar mão, deck, campo, turno, fases, recursos e informação oculta; gerar apenas ações permitidas em cada fase.

**Importância:** Crítica

**Aulas:**
1. Modelando o estado da partida — Definir uma estrutura de estado completa e serializável para a API
2. Geração de ações legais — Implementar (conceitualmente) um gerador de ações válidas por fase do turno
3. Estado visível vs. oculto — Separar estado completo e estado parcial para decisões da IA

---

### Tópico 3: Máquinas de estado e sistemas baseados em regras

**Explicação:** Usar FSM para fases da partida e comportamentos da CPU; decisões do tipo "se vida baixa e há cura, usar cura".

**Importância:** Alta

**Aulas:**
1. FSM para fases da partida — Modelar o fluxo da partida como máquina de estados
2. Decisões baseadas em regras — Escrever regras prioritizadas para cenários comuns da CPU
3. Limites das regras puras — Reconhecer cenários em que FSM + regras não bastam

---

### Tópico 4: Utility AI, avaliação e gestão estratégica

**Explicação:** Pontuar cartas e jogadas (dano, defesa, custo, risco); funções de avaliação de posição; gestão de recursos; combos e planejamento de objetivos.

**Importância:** Alta

**Aulas:**
1. Introdução à Utility AI — Calcular utilidade de uma jogada e escolher a de maior score
2. Funções de avaliação de posição — Construir uma função heurística de avaliação de estado
3. Gerenciamento de recursos — Tomar decisões de curto vs. longo prazo sobre recursos limitados
4. Combos e sinergias — Detectar e priorizar combos viáveis no estado atual
5. Planejamento de objetivos — Selecionar objetivo tático dominante antes de pontuar jogadas individuais

---

### Tópico 5: Árvores de decisão, Minimax e MCTS

**Explicação:** Simular jogadas e respostas do adversário; minimax com poda alpha-beta; Monte Carlo Tree Search; trade-offs de latência na API.

**Importância:** Alta

**Aulas:**
1. Árvores de decisão e busca — Construir uma árvore de jogadas legais com horizonte de N turnos
2. Minimax e poda Alpha-Beta — Aplicar minimax com poda para reduzir nós avaliados
3. Monte Carlo Tree Search (MCTS) — Entender seleção, expansão, simulação e retropropagação no contexto de card games
4. Busca vs. latência na API — Definir limites de busca compatíveis com serviço em tempo real

---

### Tópico 6: Probabilidade e informação oculta

**Explicação:** Estimar cartas no deck ou na mão do oponente quando o jogo não revela tudo; incorporar incerteza nas decisões.

**Importância:** Média-alta

**Aulas:**
1. Estimativa de cartas ocultas — Calcular distribuições plausíveis de cartas desconhecidas
2. Decisões sob incerteza — Incorporar incerteza na pontuação de jogadas

---

### Tópico 7: Perfis da CPU, dificuldade e aleatoriedade

**Explicação:** Criar adversários com perfis distintos; ajustar profundidade, precisão e margem de erro; variar decisões para evitar previsibilidade total.

**Importância:** Alta

**Aulas:**
1. Perfis estratégicos da CPU — Parametrizar perfis alterando pesos de utility e objetivos
2. Níveis de dificuldade — Criar escalonamento de dificuldade sem reescrever toda a IA
3. Aleatoriedade controlada — Introduzir ruído ou seleção estocástica sem quebrar o nível de jogo

---

### Tópico 8: Testes, balanceamento e arquitetura da IA

**Explicação:** Simulação automática de partidas; análise de vitórias e derrotas; separar domínio, geração de jogadas, avaliação e execução; integração API ↔ Unity.

**Importância:** Crítica

**Aulas:**
1. Simulação e balanceamento — Medir win rate e detectar estratégias dominantes ou quebradas
2. Arquitetura da IA no jogo — Desenhar camadas da IA alinhadas à API de serviço e ao cliente Unity
3. Integração API ↔ Unity — Mapear responsabilidades entre serviço (IA) e cliente (apresentação)

---

### Tópico 9: Aprendizado por reforço (avançado)

**Explicação:** Fundamentos de RL e self-play como caminho avançado; avaliação de viabilidade frente a utility e busca.

**Importância:** Média

**Aulas:**
1. Fundamentos de RL para jogos — Entender o ciclo agente–ambiente–recompensa em card games
2. Self-play e treinamento — Avaliar viabilidade e custo de RL frente a utility/busca no projeto

---

## Caminho de Aprendizado

| Fase | Tópicos | Quantidade de aulas | Duração estimada |
|------|---------|---------------------|------------------|
| Fase 1 — Fundamentos | Tópicos 1–2 | 5 | ~4 horas |
| Fase 2 — Decisão prática | Tópicos 3–4 | 8 | ~7 horas |
| Fase 3 — Busca e incerteza | Tópicos 5–6 | 6 | ~5 horas |
| Fase 4 — Produção | Tópicos 7–8 | 6 | ~5 horas |
| Fase 5 — Avançado | Tópico 9 | 2 | ~2 horas |
| **Total** | **9 tópicos** | **22 aulas** | **~23 horas** |

---

## Preferências do Estudante

- Nível iniciante — nunca estudou IA para jogos
- Objetivo profissional com projeto real (API de serviço + cliente Unity)
- Card game já em desenvolvimento — foco em IA aplicável ao produto existente
- Profundidade Núcleo — competência prática para implementar CPU funcional, sem exaustão teórica
- Aulas curtas e focadas (30–60 minutos por sessão)

---

## Observações

### Profundidade Núcleo — o que inclui

- Conceitos essenciais de cada técnica com exemplos no contexto de card games
- Profundidade suficiente para implementar uma CPU funcional via API
- Utility AI como núcleo prático da decisão
- Busca (minimax/MCTS) com trade-offs de latência
- Arquitetura separando domínio, geração de jogadas, avaliação e execução
- Testes por simulação e balanceamento básico
- RL como tópico final de avaliação de viabilidade, não implementação completa

### Profundidade Núcleo — o que não inclui

- Implementação completa de RL ou treinamento em produção
- Otimizações avançadas de MCTS (RAVE, progressive widening, etc.)
- Teoria formal de jogos (Nash, mecanismos de leilão)
- Prova matemática de optimalidade
- Edge cases extremos de balanceamento competitivo esports
- Código completo de engine ou cliente Unity (foco em conceitos aplicáveis)

### Caminhos alternativos

- Se a latência da API for crítica, priorizar Tópicos 3–4 e adiar MCTS (aulas 5.3–5.4)
- Se o card game tiver pouca informação oculta, Tópico 6 pode ser condensado em revisão rápida
- Após concluir o plano, aprofundar em RL ou otimizações de MCTS conforme necessidade do produto
