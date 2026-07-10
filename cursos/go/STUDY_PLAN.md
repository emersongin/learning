# Plano de Estudo: Go (Golang)

**Criado em:** 2026-07-10  
**Nível do estudante:** Iniciante (com base em outras linguagens)  
**Meta final:** Trabalho profissional — desenvolvimento de serviços e servidores web com Go

---

## Visão Geral

Este plano guia um estudante com experiência prévia em programação desde os fundamentos da linguagem Go até a construção de servidores HTTP profissionais. O currículo foi consolidado em 20 módulos e 106 aulas, eliminando repetições e priorizando exemplos orientados a servidores web. Ao final, o estudante será capaz de projetar, implementar, testar e operar serviços Go idiomáticos com concorrência, tratamento de erros robusto e boas práticas de arquitetura.

---

## Pré-requisitos

- Conhecimento básico de programação em pelo menos uma linguagem (variáveis, funções, condicionais, loops)
- Familiaridade com linha de comando (terminal)
- Editor de código ou IDE instalado (VS Code, GoLand ou similar)
- Go 1.21 ou superior instalado (recomendado para `slices`, `maps` e `log/slog`)
- Conhecimento básico de HTTP (métodos, status codes, headers) — desejável, mas revisado no contexto de Go

---

## Estrutura dos Tópicos

### Módulo 01: Introdução ao Go

**Explicação:** Contextualiza a linguagem, configura o ambiente de desenvolvimento e apresenta os comandos essenciais do toolchain.

**Importância:** Alta

**Aulas:**
1. História e filosofia do Go — Contextualizar Go no ecossistema e entender suas decisões de design
2. Instalação e configuração do ambiente — Ter ambiente funcional e validado
3. `go run`, `go build` e `go fmt` — Usar os comandos básicos do toolchain no dia a dia
4. Estrutura de projeto, `package main` e `main()` — Criar e executar um projeto Go mínimo

---

### Módulo 02: Tipos, Variáveis e Controle de Fluxo

**Explicação:** Cobre tipos fundamentais, operadores, escopo e todas as estruturas de controle de fluxo da linguagem.

**Importância:** Alta

**Aulas:**
1. Variáveis e declaração — Declarar e usar variáveis de forma idiomática
2. Constantes e `iota` — Modelar valores fixos e enums
3. Tipos primitivos e inferência — Escolher tipos adequados e usar inferência com segurança
4. Operadores e conversão de tipos — Operar valores e converter tipos sem surpresas
5. Escopo — Prever visibilidade e evitar bugs de escopo
6. `if`/`else` e `switch` — Controlar fluxo com condicionais idiomáticas
7. `for`, `break`, `continue` e `range` — Iterar estruturas de dados com `for` e `range`

---

### Módulo 03: Funções

**Explicação:** Explora funções em profundidade, incluindo closures e o padrão `defer` essencial para cleanup em servidores.

**Importância:** Alta

**Aulas:**
1. Declaração e chamada de funções — Definir e invocar funções corretamente
2. Retorno múltiplo e named returns — Usar retornos múltiplos, padrão comum em Go
3. Funções variádicas — Criar funções com número variável de argumentos
4. Funções anônimas e closures — Usar closures em callbacks e handlers HTTP
5. Recursão e `defer` — Aplicar `defer` para cleanup (ex.: fechar conexões HTTP)

---

### Módulo 04: Coleções

**Explicação:** Arrays, slices, maps e os pacotes utilitários `slices` e `maps` da biblioteca padrão.

**Importância:** Alta

**Aulas:**
1. Arrays — Diferenciar arrays de slices e quando usar cada um
2. Slices — fundamentos — Manipular slices como coleção principal em Go
3. Capacidade e crescimento de slices — Gerenciar crescimento de slices com consciência de custo
4. Maps — Usar maps para lookup eficiente
5. Coleções aninhadas e pacotes `slices`/`maps` — Combinar coleções e usar helpers da stdlib

---

### Módulo 05: Structs e Modelagem

**Explicação:** Modelagem de dados com structs, composição, tags e embedding — base para entidades de APIs HTTP.

**Importância:** Alta

**Aulas:**
1. Declaração e uso de structs — Modelar entidades (ex.: `User`, `Request`) com structs
2. Composição e embedding — Reutilizar comportamento via composição
3. Tags em structs — Preparar structs para serialização em APIs HTTP
4. Comparação entre structs — Saber quando structs podem ser comparadas com `==`

---

### Módulo 06: Ponteiros

**Explicação:** Semântica de ponteiros, referência vs valor e impacto em funções e structs.

**Importância:** Alta

**Aulas:**
1. Endereços de memória e ponteiros — Ler e escrever via ponteiros
2. Referência vs valor — Escolher passagem por valor ou referência
3. Ponteiros em funções e structs — Modificar estado compartilhado com segurança

---

### Módulo 07: Métodos e Interfaces

**Explicação:** Métodos, receivers, interfaces implícitas e polimorfismo idiomático — incluindo `http.Handler`.

**Importância:** Alta

**Aulas:**
1. Métodos e receivers — Associar comportamento a tipos com métodos
2. Interfaces — fundamentos — Definir contratos desacoplados (ex.: `http.Handler`)
3. Interface vazia (`any`) — Trabalhar com tipos dinâmicos quando necessário
4. Type assertion e type switch — Inspecionar tipos em runtime com segurança
5. Polimorfismo idiomático — Aplicar o princípio "accept interfaces, return structs"

---

### Módulo 08: Tratamento de Erros

**Explicação:** Erros como valores, wrapping, erros customizados e mapeamento para respostas HTTP.

**Importância:** Alta

**Aulas:**
1. Interface `error` e `errors.New` — Retornar e verificar erros de forma idiomática
2. `fmt.Errorf` e error wrapping — Enriquecer erros preservando a cadeia original
3. `errors.Is` e `errors.As` — Inspecionar erros em camadas (handler → service → repo)
4. Erros customizados e sentinel errors — Modelar erros de domínio para APIs HTTP
5. `panic` e `recover` — Reservar panic para falhas irrecuperáveis; mapear erros para status HTTP

---

### Módulo 09: Pacotes e Módulos

**Explicação:** Organização de código, `go mod`, convenções de projeto e recursos modernos (`embed`, `go work`, `internal`).

**Importância:** Alta

**Aulas:**
1. Criação e organização de pacotes — Estruturar código em pacotes coesos
2. Exportação e encapsulamento — Controlar o que é exposto ao consumidor
3. `go mod` e dependências — Gerenciar dependências de um serviço HTTP
4. `init()`, `internal` e `go work` — Organizar monorepos e código não exportável
5. `embed` e layout idiomático de projetos — Montar layout de projeto web com assets embutidos

---

### Módulo 10: Strings e Processamento de Texto

**Explicação:** Manipulação de texto, Unicode, conversões e expressões regulares aplicadas a input HTTP.

**Importância:** Média

**Aulas:**
1. Strings, bytes e runes — Manipular texto em nível de caractere e byte
2. Unicode — Tratar texto internacional em rotas HTTP
3. Pacote `strconv` — Parsear query params e form data
4. Pacote `strings` — Processar paths, headers e payloads textuais
5. Pacote `regexp` — Validar e extrair padrões em input de usuário

---

### Módulo 11: I/O, JSON e Tempo

**Explicação:** Entrada/saída, abstrações `io`, serialização JSON e manipulação de tempo para servidores web.

**Importância:** Alta

**Aulas:**
1. Pacote `fmt` e I/O básica — Formatar saída e logs básicos
2. `bufio` e `os` — Ler/escrever com eficiência
3. Leitura e escrita de arquivos — Persistir dados simples em arquivo
4. `io.Reader` e `io.Writer` — Trabalhar com bodies HTTP como streams
5. `encoding/json` — Serializar respostas e parsear requests JSON
6. Pacote `time` — Tratar timestamps, timeouts e rate limiting

---

### Módulo 12: Concorrência

**Explicação:** Goroutines, channels, sincronização e worker pools para servidores concorrentes.

**Importância:** Alta

**Aulas:**
1. Goroutines — Executar tarefas em paralelo
2. Channels — fundamentos — Coordenar goroutines com channels
3. Buffered channels e `select` — Implementar timeouts e múltiplas fontes de eventos
4. Fechamento de channels, `range` e deadlocks — Encerrar pipelines e evitar bloqueios
5. `WaitGroup` e `Mutex` — Proteger estado compartilhado em handlers
6. `RWMutex`, `Atomic`, `sync.Once`, `sync.Pool` e worker pools — Otimizar servidores HTTP concorrentes

---

### Módulo 13: Concorrência Avançada e Context

**Explicação:** Pipelines, fan-in/fan-out, `context`, graceful shutdown e patterns idiomáticos para serviços web.

**Importância:** Alta

**Aulas:**
1. Fan-in e fan-out — Escalar processamento de requests
2. Pipelines — Montar pipelines de transformação de dados
3. Cancelamento e `context` — Propagar cancelamento de requests HTTP
4. Graceful shutdown — Desligar servidor HTTP sem derrubar requests ativos
5. Pipeline pattern e context propagation — Aplicar patterns em arquitetura de serviços web

---

### Módulo 14: Generics e Reflection

**Explicação:** Programação genérica (Go 1.18+) e introspecção em runtime com `reflect`.

**Importância:** Média

**Aulas:**
1. Type parameters e constraints — Escrever funções genéricas reutilizáveis
2. Structs e interfaces genéricas — Modelar estruturas de dados genéricas
3. Casos idiomáticos de generics — Aplicar generics com critério em APIs
4. Pacote `reflect` — fundamentos — Inspecionar tipos dinamicamente
5. Valores dinâmicos e pitfalls de reflection — Usar reflection com parcimônia em handlers genéricos

---

### Módulo 15: Testes e Ferramentas

**Explicação:** Testes unitários, benchmarks, fuzzing e ferramentas essenciais do ecossistema Go.

**Importância:** Alta

**Aulas:**
1. Pacote `testing` — fundamentos — Escrever e rodar testes unitários
2. Table-driven tests — Cobrir múltiplos cenários de handlers HTTP
3. Benchmarks e coverage — Medir performance de endpoints
4. Mocks sem frameworks e test helpers — Testar camadas HTTP com dependências isoladas
5. Fuzz testing — Encontrar inputs inesperados em parsers HTTP
6. `gofmt`, `govet` e `staticcheck`/`golangci-lint` — Integrar qualidade no fluxo de desenvolvimento
7. `go generate` e build tags — Automatizar artefatos e compilar por plataforma

---

### Módulo 16: Performance e Runtime

**Explicação:** Profiling, otimização de memória, internals do runtime e memory model.

**Importância:** Alta

**Aulas:**
1. Profiling e `pprof` — Identificar gargalos em produção
2. Escape analysis e alocação — Reduzir alocações em hot paths
3. Garbage Collector — prática — Entender trade-offs de alocação em servidores
4. Stack vs heap e scheduler — Compreender como o runtime executa concorrência
5. Race conditions e memory model — Escrever código concorrente correto

---

### Módulo 17: Redes e HTTP

**Explicação:** Fundamentos de rede, servidor e cliente HTTP, middleware e streaming.

**Importância:** Alta

**Aulas:**
1. Pacote `net` (TCP) — Entender camada abaixo de HTTP
2. Servidor HTTP — fundamentos — Criar servidor web funcional
3. Cliente HTTP — Consumir APIs externas a partir do servidor
4. Middleware manual — Compor comportamento transversal em rotas
5. Streaming HTTP — Servir dados grandes sem carregar tudo em memória

---

### Módulo 18: Arquitetura, Patterns e CLI

**Explicação:** Design idiomático, patterns de desacoplamento, CLI para configurar servidores e logging estruturado.

**Importância:** Alta

**Aulas:**
1. Design idiomático e separação por pacotes — Estruturar serviço web em camadas
2. Anti-patterns e clean code em Go — Evitar armadilhas em projetos profissionais
3. Functional options, DI manual, builder e repository — Montar servidor HTTP configurável e testável
4. Flags e argumentos de CLI — Criar binário com flags (porta, config) para o servidor
5. CLI interativa, configuração e `log/slog` — Configurar e observar servidores web em produção

---

### Módulo 19: Segurança e Robustez

**Explicação:** Validação de input, timeouts, limites de concorrência e templates seguros para servidores web.

**Importância:** Alta

**Aulas:**
1. Validação e sanitização de input — Rejeitar input malformado ou perigoso
2. Timeout e limite de concorrência — Proteger servidor contra sobrecarga
3. Segurança em I/O — Evitar vulnerabilidades em endpoints de arquivo
4. `html/template` — Renderizar páginas web sem injeção de HTML

---

### Módulo 20: Projetos Práticos e Capstone

**Explicação:** Projetos guiados progressivos e projeto final integrador de servidor web profissional.

**Importância:** Alta

**Aulas:**
1. Projeto: sistema CLI — Consolidar fundamentos fora de HTTP em contexto prático
2. Projeto: parser — Processar input estruturado (útil para middlewares)
3. Projeto: cache em memória — Gerenciar estado compartilhado em servidor
4. Projeto: worker concorrente — Processar jobs em background do servidor HTTP
5. Projeto: API HTTP pura — Construir API web completa e idiomática
6. Projeto: sistema de filas — Desacoplar processamento de requests HTTP
7. Projeto: pipeline concorrente — Processar fluxo de dados em etapas paralelas
8. Capstone — arquitetura e setup — Planejar serviço web completo de ponta a ponta
9. Capstone — HTTP, concorrência e persistência — Implementar servidor web com persistência simples (`database/sql`)
10. Capstone — logs, shutdown, testes e profiling — Entregar serviço web pronto para ambiente profissional

---

## Caminho de Aprendizado

| Fase | Módulos | Aulas | Duração estimada |
|------|---------|-------|------------------|
| Fase 1 — Fundamentos | 01–04 | 21 | ~21 horas |
| Fase 2 — Modelagem e tipos | 05–08 | 17 | ~17 horas |
| Fase 3 — Ecossistema e dados | 09–11 | 16 | ~16 horas |
| Fase 4 — Concorrência | 12–13 | 11 | ~11 horas |
| Fase 5 — Recursos avançados | 14–15 | 12 | ~12 horas |
| Fase 6 — Performance e HTTP | 16–17 | 10 | ~10 horas |
| Fase 7 — Arquitetura profissional | 18–19 | 9 | ~9 horas |
| Fase 8 — Projetos e capstone | 20 | 10 | ~10 horas |
| **Total** | **20** | **106** | **~106 horas** |

*Duração estimada assume ~1 hora por aula (inclui prática). Ajuste conforme ritmo individual.*

---

## Preferências do Estudante

- Nível iniciante em Go, com base sólida em outras linguagens
- Reforço de tópicos já estudados anteriormente
- Objetivo profissional: servidores web e serviços HTTP
- Foco exclusivo em Go e biblioteca padrão (sem frameworks externos de roteamento)
- Exemplos e projetos orientados a servidor HTTP sempre que aplicável
- Currículo consolidado (20 módulos) sem perda de qualidade de conteúdo

---

## Observações

### Consolidação realizada

O currículo original de 30 módulos foi consolidado em 20, eliminando sobreposições:

| Tópico duplicado | Resolução |
|------------------|-----------|
| Organização idiomática (M10 + M24) | Centralizada no M09 (pacotes) e M18 (arquitetura) |
| `gofmt` / `go fmt` (M01 + M25) | M01: uso básico; M15: ecossistema de ferramentas |
| Benchmarking (M20 + M21) | M15: benchmarks em testes; M16: profiling e otimização |
| GC / memória (M21 + M22) | Unificado no M16 |
| Pipeline / Context (M17 + M28) | Unificado no M13 |
| `golint` (deprecado) | Substituído por `staticcheck`/`golangci-lint` no M15 |

### Lacunas adicionadas

- `defer`, `iota`, `init()`, pacote `internal`
- `io` (Reader/Writer), `embed`, `go work`
- Pacotes `slices`/`maps` (Go 1.21+)
- `sync.Once`, `sync.Pool`, fechamento de channels
- Erros customizados / sentinel errors
- `testing/fuzz`, `log/slog`, `html/template`
- `database/sql` no capstone (M20.9)

### Limites de escopo (não incluído)

- Frameworks de roteamento externos (Gin, Echo, Chi, etc.)
- gRPC e protocol buffers
- Docker, Kubernetes e deploy em nuvem
- OpenTelemetry e observabilidade distribuída
- GraphQL
- Mensageria (Kafka, RabbitMQ)

### Caminhos alternativos

- Após concluir o plano, explorar frameworks HTTP, gRPC ou observabilidade como módulos avançados opcionais
- O capstone (M20.8–20.10) pode ser adaptado para domínio específico do estudante (e-commerce, auth, etc.)
