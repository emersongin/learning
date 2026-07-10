# Plano de Estudo: Otimização e Performance

**Criado em:** 2026-07-10  
**Nível do estudante:** Iniciante (com alguns conceitos básicos)  
**Meta final:** Trabalho profissional — aplicar técnicas de otimização e performance em sistemas backend

---

## Visão Geral

Este plano guia um estudante iniciante — que já conhece conceitos básicos e talvez tenha construído algo sem consolidar a compreensão — desde os fundamentos de performance em sistemas até técnicas práticas usadas em produção. O currículo cobre seis módulos e 35 aulas, abordando concorrência, jobs assíncronos, cache (com foco no padrão Cache Aside), otimização SQL e CDN. Ao final, o estudante será capaz de identificar gargalos, escolher estratégias de otimização adequadas e aplicar padrões profissionais de performance em backends reais.

---

## Pré-requisitos

- Conhecimento básico de programação (variáveis, funções, condicionais, loops)
- Familiaridade com APIs HTTP e backends (requisições, respostas, banco de dados)
- Noções básicas de SQL (SELECT, INSERT, JOIN)
- Experiência prévia com algum backend (qualquer linguagem) — desejável, mas não obrigatório
- Acesso a um ambiente de desenvolvimento com terminal e editor de código

---

## Estrutura dos Tópicos

### Módulo 01: Fundamentos de Performance em Sistemas

**Explicação:** Estabelece a base mental para otimização: latência, throughput, gargalos, trade-offs e como pensar em performance de forma profissional antes de aplicar técnicas específicas.

**Importância:** Alta

**Aulas:**
1. Por que performance importa — Explicar por que otimização é decisão de negócio, não só técnica
2. Latência, throughput e percentis — Ler e interpretar métricas básicas de performance (p50, p95, p99)
3. Identificando gargalos — Aplicar o ciclo medir → analisar → otimizar para encontrar gargalos
4. Trade-offs em otimização — Avaliar trade-offs antes de otimizar prematuramente (custo, complexidade, consistência)
5. Ferramentas e observabilidade básica — Conhecer ferramentas (APM, logs, profiling) e saber quando usar cada uma

---

### Módulo 02: Concorrência e Paralelismo

**Explicação:** Diferencia concorrência de paralelismo, apresenta modelos de execução (threads, processos, event loop) e quando cada abordagem faz sentido em sistemas reais.

**Importância:** Alta

**Aulas:**
1. Concorrência vs paralelismo — Distinguir concorrência de paralelismo em cenários reais de backend
2. Threads, processos e memória — Entender threads, processos e implicações de memória compartilhada
3. Modelos de concorrência — Escolher o modelo adequado ao tipo de carga (threads, event loop, actors)
4. Sincronização e condições de corrida — Identificar e prevenir condições de corrida com locks e mutexes
5. CPU-bound vs I/O-bound — Classificar workloads e escolher estratégia de execução adequada
6. Quando usar concorrência — Decidir com critério se vale usar concorrência ou manter processamento sequencial

---

### Módulo 03: Jobs Assíncronos

**Explicação:** Cobre processamento em background, filas de mensagens, desacoplamento de tarefas pesadas e como tirar trabalho do caminho crítico da requisição.

**Importância:** Alta

**Aulas:**
1. Introdução a jobs assíncronos — Explicar o papel dos jobs assíncronos em backends e por que desacoplar trabalho
2. Filas de mensagens — Descrever o fluxo produtor → fila → consumidor e conceitos de brokers
3. Workers e processamento em background — Projetar um fluxo básico com workers escaláveis
4. Retries e dead letter queues — Implementar estratégia de retry e DLQ com idempotência
5. Padrões de integração — Escolher o padrão adequado (fire-and-forget, outbox, agendamento)
6. Monitoramento de jobs — Monitorar saúde e performance de jobs assíncronos em produção

---

### Módulo 04: Cache e o padrão Cache Aside

**Explicação:** Apresenta estratégias de cache, invalidação, consistência e o padrão Cache Aside na prática: quando usar, como implementar e armadilhas comuns.

**Importância:** Alta

**Aulas:**
1. Fundamentos de cache — Identificar candidatos a cache em um sistema e onde o cache se encaixa
2. Estratégias de cache — Diferenciar write-through, write-behind, read-through e cache aside
3. Cache Aside Pattern — Implementar o fluxo completo do Cache Aside corretamente
4. Invalidação e consistência — Invalidar cache sem corromper dados (consistência eventual)
5. TTL e políticas de eviction — Configurar TTL e políticas de eviction adequadas (LRU, LFU)
6. Cache distribuído na prática — Usar cache distribuído (Redis/Memcached) em cenários profissionais

---

### Módulo 05: Otimização SQL

**Explicação:** Foca em performance de banco de dados: índices, planos de execução, queries lentas, problema N+1 e boas práticas de modelagem orientada a performance.

**Importância:** Alta

**Aulas:**
1. Como o banco executa queries — Entender o caminho de execução (parser, planner, executor)
2. Índices — fundamentos — Criar índices adequados para queries frequentes e evitar índices desnecessários
3. Planos de execução — Ler planos de execução com EXPLAIN/EXPLAIN ANALYZE e identificar problemas
4. Queries lentas — Diagnosticar e corrigir full scans, joins ineficientes e subqueries problemáticas
5. Problema N+1 — Identificar e resolver o problema N+1 (eager loading, batch, cache)
6. Paginação e agregações — Otimizar paginação (OFFSET vs cursor) e agregações em produção

---

### Módulo 06: CDN e Entrega de Conteúdo na Borda

**Explicação:** Explica como CDNs reduzem latência para usuários finais, cache na borda, distribuição geográfica e quando faz sentido usar CDN em produção.

**Importância:** Média-Alta

**Aulas:**
1. O que é uma CDN — Explicar como uma CDN reduz latência com edge servers e distribuição geográfica
2. Cache na borda vs aplicação — Diferenciar camadas de cache (CDN vs Redis) e suas funções
3. Conteúdo estático e dinâmico — Decidir o que servir via CDN e o que manter na origem
4. Configuração prática — Configurar CDN com origins, headers de cache e TTL adequados
5. Impacto em métricas — Medir o impacto de CDN em latência percebida, TTFB e Core Web Vitals
6. Quando usar (e não usar) CDN — Avaliar custo-benefício e anti-patterns na adoção de CDN

---

## Caminho de Aprendizado

| Fase | Módulos | Quantidade de aulas | Duração estimada |
|------|---------|---------------------|------------------|
| Fase 1 — Fundamentos | M01 | 5 | 2,5–5 horas |
| Fase 2 — Execução | M02, M03 | 12 | 6–12 horas |
| Fase 3 — Cache | M04 | 6 | 3–6 horas |
| Fase 4 — Dados | M05 | 6 | 3–6 horas |
| Fase 5 — Entrega | M06 | 6 | 3–6 horas |
| **Total** | **6 módulos** | **35 aulas** | **17,5–35 horas** |

---

## Preferências do Estudante

- Nível iniciante com alguns conceitos básicos já conhecidos
- Já construiu algo antes, mas sem consolidar a compreensão dos conceitos
- Objetivo profissional: aplicar técnicas de performance em backends reais
- Foco em padrões e decisões arquiteturais, não em uma linguagem específica
- Aulas curtas (30–60 minutos cada), adequadas para sessões individuais de estudo

---

## Observações

### Ordem pedagógica

O currículo segue a progressão: **fundamentos → execução (concorrência/jobs) → cache (aplicação e borda) → banco de dados**.

```
M01 Fundamentos → M02 Concorrência → M03 Jobs → M04 Cache Aside → M05 SQL → M06 CDN
```

### Limites de escopo (não incluído)

- Otimização de frontend (JavaScript, React, CSS)
- Performance de mobile ou game engines
- Kubernetes, auto-scaling e infraestrutura de nuvem em profundidade
- OpenTelemetry e observabilidade distribuída avançada
- Sharding de banco de dados e replicação em profundidade
- Load balancing e rate limiting (podem ser módulos avançados futuros)
- Implementação completa de um projeto end-to-end (foco conceitual e decisões arquiteturais)

### Caminhos alternativos

- Após concluir o plano, explorar módulos avançados: load balancing, rate limiting, sharding, observabilidade distribuída
- O estudante pode aprofundar em uma linguagem específica (Go, Node.js, Python) aplicando os conceitos aprendidos
- Módulos 04 e 06 podem ser estudados em paralelo após o M03, se o estudante preferir focar em cache antes de SQL
