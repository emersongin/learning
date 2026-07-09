---
module_number: 4
lesson_in_module: 8
lesson_number: 4-8
lesson_name: Padrão Controller
captured_date: 2026-07-09
course: modelagem-de-dominio-ddd
---

# Módulo 4 — Análise Orientada a Objetos (OOA)
## Aula 8: Padrão Controller

**Progresso:** 32/129 aulas · Módulo 4 (7/12 concluídas)  
**Objetivo:** modelar controladores para fluxos de aplicação.

---

## 1. Introdução

Nas aulas anteriores você aprendeu a distribuir responsabilidades com **Especialista em Informação**, **Criador**, **Baixo Acoplamento** e **Alta Coesão**. Hoje entra um padrão que responde a outra pergunta:

> **Quando um evento do sistema acontece — um clique, uma requisição, um gatilho externo — quem deve receber e coordenar essa ação?**

O **Padrão Controller** (Controller Pattern) atribui essa responsabilidade a uma classe que representa o **fluxo de um caso de uso** ou o **sistema como um todo**, sem concentrar regras de negócio.

**Por que isso importa?**

- Evita que a interface (tela, API, CLI) fale diretamente com dezenas de objetos de domínio
- Centraliza a **orquestração** do fluxo, mantendo o domínio rico e coeso
- Prepara o terreno para **Serviços de Aplicação** e **Casos de Uso** (Módulo 13)

**Onde você vai usar isso?**

- Ao modelar "quem coordena" um fluxo como *Registrar Empréstimo*, *Finalizar Pedido* ou *Aprovar Reserva*
- Ao revisar designs onde a UI ou um "Service" genérico acumula lógica de negócio
- Ao decidir onde colocar a coordenação sem violar Especialista em Informação

---

## 2. Teoria

### O que é o Controller?

O Controller é uma heurística GRASP que diz:

> **Atribua a responsabilidade de tratar um evento de sistema a uma classe que representa o sistema, um cenário de caso de uso ou uma sessão — não a um objeto de domínio individual.**

Em outras palavras: quando algo **externo** dispara uma operação, precisa existir um ponto de entrada que **recebe o evento** e **delega** o trabalho real para quem tem a informação e o comportamento certos.

### Três formas de Controller

| Tipo | Representa | Exemplo |
|---|---|---|
| **Controller de sistema** | O sistema inteiro ou subsistema | `SistemaDeBiblioteca`, `SistemaDeVendas` |
| **Controller de caso de uso** | Um fluxo específico | `RegistrarEmprestimo`, `ProcessarPagamento` |
| **Controller de sessão** | O estado de uma interação do usuário | `SessaoDeCompra`, `SessaoDeAtendimento` |

Na prática, o mais comum em modelagem de domínio é o **Controller de caso de uso** — uma classe (ou módulo) por fluxo relevante.

### O que o Controller faz — e o que NÃO faz

**Faz (responsabilidades de coordenação):**

- Recebe o evento/solicitação do mundo externo
- Localiza ou carrega os objetos de domínio necessários (via repositório, fábrica, etc.)
- Invoca comportamentos nos objetos certos
- Orquestra a sequência: validar pré-condições → executar → persistir → retornar resultado
- Trata falhas de fluxo (objeto não encontrado, operação inválida)

**NÃO faz (não é responsabilidade do Controller):**

- Calcular totais, aplicar descontos, verificar elegibilidade — isso é do **domínio**
- Conhecer detalhes de banco de dados, HTTP ou e-mail — isso é **infraestrutura**
- Acumular regras de negócio "porque é mais fácil colocar aqui"

Uma regra mental útil:

```
Controller = maestro
Domínio    = músicos que sabem tocar
UI/API     = plateia que pede a música
```

O maestro não toca todos os instrumentos — ele coordena quem toca.

### Relação com as aulas anteriores

```mermaid
flowchart LR
    UI["UI / API / Evento externo"] --> C["Controller\n(caso de uso)"]
    C --> R["Repositório / Fábrica"]
    C --> D1["Objeto de Domínio A\n(Especialista em Informação)"]
    C --> D2["Objeto de Domínio B\n(Criador / comportamento)"]
    D1 --> D2
```

- **Especialista em Informação**: o Controller delega cálculos e decisões para quem tem os dados
- **Criador**: o Controller não cria objetos de domínio se outro conceito já é o Criador natural
- **Baixo Acoplamento**: a UI conhece só o Controller, não o grafo inteiro do domínio
- **Alta Coesão**: cada Controller cuida de **um** fluxo, não de tudo

### Controller ≠ Controller de MVC

Cuidado com a homonímia. Em frameworks web, "Controller" muitas vezes significa a camada que recebe HTTP e renderiza views. No contexto de OOA/GRASP:

| GRASP Controller | MVC Controller (web) |
|---|---|
| Coordena caso de uso | Recebe requisição HTTP |
| Vive na camada de aplicação | Vive na camada de apresentação |
| Não contém regra de negócio | Às vezes acumula regra por conveniência |
| Nome reflete o caso de uso | Nome reflete o recurso/rota |

Na modelagem de domínio, o equivalente conceitual do GRASP Controller costuma ser um **Serviço de Aplicação** ou um **Handler de Caso de Uso** — nomes que deixam a intenção mais clara.

---

## 3. Exemplos simples

### Exemplo 1 — Biblioteca: Registrar Empréstimo

**Cenário:** o bibliotecário registra o empréstimo de um livro para um membro.

**Sem Controller (problemático):**

A tela chama diretamente `Membro`, `Livro`, `Emprestimo`, repositórios e validações — a UI vira orquestradora e o fluxo fica espalhado.

**Com Controller:**

```
RegistrarEmprestimo (Controller)
├── Responsabilidades:
│   ├── Receber solicitação (membroId, livroId)
│   ├── Buscar Membro e Livro
│   ├── Pedir a Membro que registre o empréstimo (ou pedir a Livro que seja emprestado)
│   ├── Persistir o Emprestimo criado
│   └── Retornar confirmação ou erro
└── Colaboradores: RepositorioDeMembros, RepositorioDeLivros, RepositorioDeEmprestimos
```

**Onde fica a regra de negócio?**

- "Membro pode emprestar?" → `Membro.podeEmprestar()`
- "Livro está disponível?" → `Livro.estaDisponivel()`
- "Criar Emprestimo com data e prazo" → `Membro.registrarEmprestimo(livro)` ou `Emprestimo.criar(membro, livro)` (Criador)

O Controller **não** decide se o membro está inadimplente — ele **pergunta** ao domínio.

### Exemplo 2 — E-commerce: Finalizar Pedido

```
FinalizarPedido (Controller)
├── Recebe: pedidoId, dadosDePagamento
├── Carrega Pedido do repositório
├── Invoca pedido.finalizar()  ← domínio valida estado, itens, estoque
├── Invoca gateway de pagamento (infra, via interface)
├── Persiste mudanças
└── Retorna resultado
```

Se `pedido.finalizar()` falhar porque o pedido já foi cancelado, o Controller propaga o erro — não inventa a regra.

### Exemplo 3 — Quando NÃO criar um Controller separado

Se o fluxo é trivialmente uma única mensagem a um objeto de domínio:

- "Consultar saldo da conta" → pode ir direto ao `Conta` (Especialista em Informação)
- Não precisa de `ConsultarSaldoController` se não há orquestração

Controller aparece quando há **múltiplos passos** e **múltiplos colaboradores**.

---

## 4. Casos de borda

- **Fluxo transacional longo:** o Controller coordena, mas regras de compensação e sagas são modelos à parte (Módulo 7). O Controller não deve virar um "script de 200 linhas".
- **Múltiplos pontos de entrada para o mesmo fluxo:** API REST, CLI e evento de fila podem disparar *Finalizar Pedido*. O Controller de caso de uso é o mesmo; os adaptadores de entrada são diferentes.
- **Controller que precisa de muitos repositórios:** sinal de que o caso de uso pode estar grande demais — considere dividir em sub-casos ou revisar limites de agregado.
- **Objeto de domínio pedindo ajuda ao Controller:** inversão errada. O domínio nunca deve depender do Controller. A seta vai sempre **do Controller para o domínio**.
- **Sessão com estado temporário:** `SessaoDeCompra` pode manter itens "no carrinho" antes de virar um `Pedido`. O Controller de sessão gerencia esse estado transitório; quando o pedido é confirmado, delega a criação ao domínio (Criador).

---

## 5. Erros comuns

| Erro | Por que é problema | Correção |
|---|---|---|
| **Controller gordo** ("Fat Controller") | Regras de negócio migram para o Controller; domínio fica anêmico | Mover regras para objetos de domínio; Controller só orquestra |
| **UI como Controller** | Tela/API conhece todo o grafo de objetos | Introduzir Controller de caso de uso entre UI e domínio |
| **Um Controller para tudo** | `SistemaDeVendas` com 40 métodos — baixa coesão | Um Controller por caso de uso relevante |
| **Controller criando objetos sem ser Criador** | Viola Creator; acoplamento artificial | Delegar criação a quem é Criador natural |
| **Confundir com MVC** | Lógica de apresentação misturada com orquestração | Separar camada de apresentação da camada de aplicação |
| **Controller acessando banco diretamente** | Vazamento de infraestrutura | Usar repositórios/interfaces |

---

## 6. Boas práticas

1. **Nomeie pelo caso de uso**, não por tecnologia: `RegistrarEmprestimo`, não `EmprestimoController` (que soa como CRUD genérico).
2. **Mantenha o Controller fino:** se você está escrevendo `if/else` de regra de negócio, pare e pergunte qual conceito de domínio deveria saber isso.
3. **Um fluxo, um Controller:** alta coesão no nível de aplicação.
4. **Use CRC para validar:** liste Responsabilidades e Colaboradores do Controller; se a lista de responsabilidades de *conhecimento* crescer demais, algo está no lugar errado.
5. **Teste o domínio sem o Controller:** regras de negócio devem ser testáveis isoladamente; o Controller é testado com mocks dos colaboradores.
6. **Pense em contratos de entrada/saída:** o Controller define o que entra (comando/DTO) e o que sai (resultado/erro), sem expor objetos de domínio internos desnecessariamente.

---

## 7. Resumo da aula

- O **Padrão Controller** atribui a coordenação de **eventos de sistema** a uma classe que representa um **caso de uso**, o **sistema** ou uma **sessão**.
- O Controller **orquestra** — recebe, localiza objetos, delega, persiste, retorna.
- O Controller **não contém** regras de negócio; essas ficam nos objetos de domínio (Especialista em Informação).
- Prefira **Controllers de caso de uso** com nomes expressivos e responsabilidade única.
- Não confunda com Controller de MVC: aqui estamos modelando **fluxos de aplicação**, não rotas HTTP.
- Controller complementa Creator, Especialista, Baixo Acoplamento e Alta Coesão — é o "ponto de entrada" que amarra o design.

---

## 8. Exercício

**Domínio:** sistema de reservas de restaurante.

**Cenário:** um garçom registra a chegada de um cliente que tinha reserva. O fluxo envolve:

1. Localizar a reserva pelo nome ou código
2. Verificar se a reserva está confirmada e dentro da janela de tolerância (ex.: 15 minutos)
3. Marcar a reserva como "cliente presente"
4. Alocar uma mesa disponível compatível com o tamanho do grupo
5. Registrar a ocupação da mesa

**Sua tarefa:**

1. Proponha um **Controller de caso de uso** adequado (nome + responsabilidades de coordenação).
2. Liste **três responsabilidades que NÃO devem ficar no Controller** e indique **qual conceito de domínio** deve assumi-las.
3. Monte um **cartão CRC simplificado** do Controller com pelo menos **4 colaboradores**.
4. Descreva em **3 a 5 passos** como o Controller orquestraria o fluxo, delegando ao domínio.

*Dica: use o que aprendeu sobre Especialista em Informação, Criador e Alta Coesão.*

---

## Resposta do exercício (solicitada)

### (1) Controller proposto (nome + responsabilidades)

**Nome:** `RegistrarChegadaDeReserva` (Controller de caso de uso)

**Responsabilidades (coordenação):**
- Receber a solicitação de chegada (`codigoOuNome`, `tamanhoDoGrupo`, `horarioAtual`)
- Localizar a **Reserva** correspondente (por código ou nome) via repositório
- Delegar ao domínio as validações principais (estado da reserva, janela de tolerância)
- Acionar a marcação de “cliente presente” na reserva (domínio)
- Pedir ao domínio (ou a um serviço de alocação do domínio) a escolha de uma mesa compatível e disponível
- Registrar a ocupação da mesa e associá-la à reserva (domínio)
- Persistir as mudanças (reservas/mesas) e retornar um resultado (sucesso/erro)

### (2) Três responsabilidades que NÃO devem ficar no Controller (e onde ficam)

1) **Verificar janela de tolerância (15 minutos)**
- Fica em: `Reserva` (ou `PoliticaDeTolerancia` se variar por contexto)

2) **Determinar quais mesas são compatíveis e escolher a melhor**
- Fica em: `Salao`/`MapaDeMesas` ou `PoliticaDeAlocacaoDeMesa`

3) **Marcar reserva como “cliente presente” e garantir transições válidas**
- Fica em: `Reserva`

### (3) CRC simplificado do Controller (com 4+ colaboradores)

**C — Classe:** `RegistrarChegadaDeReserva`  
**R — Responsabilidades (coordenação):**
- Localizar a reserva
- Verificar, via domínio, se a chegada pode ser registrada
- Acionar mudança de estado da reserva
- Coordenar alocação de mesa
- Coordenar registro de ocupação e persistência

**C — Colaboradores:**
- `RepositorioDeReservas`
- `RepositorioDeMesas`
- `PoliticaDeAlocacaoDeMesa`
- `Relogio`/`FonteDeTempo`
- `Reserva`
- `Mesa`

### (4) Orquestração em 3 a 5 passos

1. Buscar `Reserva` no `RepositorioDeReservas`; se não existir, retornar erro.
2. Delegar validações ao domínio: `Reserva.validarChegada(horarioAtual)`; se falhar, retornar erro.
3. Marcar presença no domínio: `Reserva.registrarChegada(horarioAtual)`.
4. Selecionar e ocupar mesa via política/domínio: escolher mesa e executar `Mesa.ocupar(Reserva, horarioAtual)`.
5. Persistir `Reserva` e `Mesa` (ou `Ocupacao`) e retornar confirmação.
