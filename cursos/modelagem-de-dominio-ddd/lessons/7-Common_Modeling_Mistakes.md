---
lesson_number: "7"
lesson_name: "Common Modeling Mistakes"
captured_date: 2026-07-04
course: modelagem-de-dominio-ddd
---

# Aula 7 — Common Modeling Mistakes

**Módulo 1 — Modeling Mindset**  
**Objetivo:** Evitar armadilhas típicas de modelagem de domínio.

---

## 1. Introdução

Nesta aula você vai aprender a **reconhecer e evitar os erros mais comuns** ao modelar um domínio. Isso importa porque um modelo ruim não falha de imediato — ele funciona no começo e depois vira dívida técnica, retrabalho e conversas confusas com especialistas.

Você vai usar isso sempre que participar de discovery, desenhar conceitos, revisar um modelo existente ou traduzir regras de negócio para software. Saber onde as pessoas erram com frequência acelera o ciclo de evolução do modelo que você estudou na aula anterior.

---

## 2. Teoria

### Por que erros de modelagem são perigosos

Um erro de modelagem não é só um bug. É uma **interpretação errada do negócio** que fica embutida no sistema. O código compila, os testes passam, mas o software passa a reforçar uma visão distorcida do domínio.

Pense no modelo como um mapa: se o mapa está errado, você pode chegar a algum lugar — mas não ao lugar certo.

### Categoria 1 — Modelar a tecnologia, não o domínio

**O erro:** começar pelo banco de dados, pela API ou pelos frameworks em vez de entender o negócio.

**Sintomas:**
- Classes chamadas `UserDTO`, `OrderTable`, `PaymentHandler`
- O modelo espelha tabelas SQL ou endpoints REST
- Especialistas de domínio não reconhecem os termos

**Por que acontece:** desenvolvedores são confortáveis com estruturas técnicas. É mais fácil modelar o que já se conhece.

**Correção:** comece pela linguagem do domínio. Pergunte: *"Como vocês chamam isso no dia a dia?"* Só depois pense em persistência e infraestrutura.

---

### Categoria 2 — Modelo anêmico (Anemic Domain Model)

**O erro:** objetos que só guardam dados, com toda a lógica em serviços externos.

```text
// Modelo anêmico — dados sem comportamento
class Pedido {
    id, clienteId, itens, status, total
}

// Toda lógica fica fora
class PedidoService {
    calcularTotal(pedido)
    aplicarDesconto(pedido, cupom)
    confirmar(pedido)
}
```

**Sintomas:**
- Entidades com getters e setters, sem regras
- Serviços enormes com dezenas de métodos
- Invariantes espalhadas em vários lugares

**Por que acontece:** parece mais simples no início e combina bem com ORMs e CRUD.

**Correção:** pergunte *"Quem é responsável por essa regra no negócio?"* Se a resposta é "o pedido", a regra deve estar no `Pedido`.

---

### Categoria 3 — Confundir entidade com valor

**O erro:** tratar tudo como entidade (com ID) ou tudo como valor (sem identidade).

| Tipo | Tem identidade? | Exemplo |
|------|-----------------|---------|
| **Entidade** | Sim — importa *qual* é | Cliente, Pedido, Conta |
| **Valor (Value Object)** | Não — importa *o que* é | Dinheiro, Endereço, CPF |

**Sintoma clássico:** dois endereços iguais com IDs diferentes, ou um CPF que muda de valor ao longo do tempo.

**Correção:** pergunte *"Se eu mudar esse atributo, ainda é a mesma coisa?"* Se não for, provavelmente é entidade. Se for substituível, provavelmente é valor.

---

### Categoria 4 — Agregados grandes demais

**O erro:** colocar muitos objetos dentro de um único agregado, criando uma unidade de consistência enorme.

**Sintomas:**
- Um agregado com dezenas de entidades filhas
- Transações longas e bloqueios frequentes
- Dificuldade para evoluir partes independentes

**Correção:** um agregado deve ser **pequeno o suficiente** para manter invariantes, mas **grande o suficiente** para garantir consistência. Pergunte: *"O que precisa mudar junto, sempre?"*

---

### Categoria 5 — Ignorar conhecimento implícito

Você já viu isso na aula sobre conhecimento explícito vs implícito. O erro aqui é **não investigar** o que os especialistas fazem automaticamente.

**Sintomas:**
- Regras "óbvias" que nunca foram documentadas
- Exceções tratadas com `if` espalhados
- Surpresas em produção: *"Ah, mas nesse caso a gente faz diferente"*

**Correção:** observe o trabalho real, faça perguntas de cenário (*"E se...?"*) e documente exceções.

---

### Categoria 6 — Linguagem inconsistente (sem Ubiquitous Language)

**O erro:** usar termos diferentes para a mesma coisa — ou o mesmo termo para coisas diferentes.

**Sintomas:**
- No código: `Customer`, `Client`, `Buyer`
- Na reunião: "cliente", "comprador", "usuário"
- Documentação com sinônimos não resolvidos

**Correção:** mantenha um glossário. Quando surgir ambiguidade, **resolva antes de codificar**.

---

### Categoria 7 — Modelar o processo, não o domínio

**O erro:** modelar o fluxo de telas ou o passo a passo de um formulário em vez dos conceitos do negócio.

**Sintoma:** classes como `Step1Form`, `CheckoutWizard`, `RegistrationFlow`.

**Correção:** separe **o que o domínio é** do **como o usuário interage**. O domínio existe independentemente da interface.

---

### Categoria 8 — Over-engineering prematuro

**O erro:** aplicar padrões DDD avançados antes de entender o domínio.

**Sintomas:**
- Event Sourcing onde CRUD bastaria
- Bounded Contexts em um sistema pequeno
- Factories, Specifications e Policies para tudo

**Correção:** comece simples. Complexidade deve **emergir da necessidade**, não da moda.

---

### Categoria 9 — Under-modeling (modelo raso demais)

**O erro:** o oposto do over-engineering — ignorar regras importantes para "entregar rápido".

**Sintomas:**
- `status: string` sem estados válidos
- Valores monetários como `float`
- Regras críticas só na camada de apresentação

**Correção:** identifique as **invariantes do negócio** e modele-as explicitamente, mesmo em um MVP.

---

### Categoria 10 — Não validar o modelo com especialistas

**O erro:** modelar sozinho e apresentar o resultado só no final.

**Sintomas:**
- Especialistas dizem *"não é bem assim"*
- Retrabalho constante
- Modelo que ninguém usa como referência

**Correção:** valide cedo e com frequência. Mostre cenários, não só diagramas.

---

## 3. Exemplos Simples

### Exemplo 1 — E-commerce: desconto mal modelado

**Errado:**
```text
class Pedido {
    precoOriginal: number
    desconto: number  // só um número solto
}
```

**Melhor:**
```text
class Pedido {
    itens: ItemPedido[]
    
    aplicarCupom(cupom: Cupom): void
    // Cupom valida se pode ser aplicado
    // Pedido recalcula total respeitando regras
}
```

O cupom é um conceito do domínio, não um número mágico.

---

### Exemplo 2 — Hospital: paciente vs atendimento

**Errado:** tratar "consulta" e "paciente" como a mesma entidade.

**Melhor:**
- `Paciente` — quem é a pessoa (entidade)
- `Consulta` — um evento específico com data, médico e status (outra entidade)
- `Prontuario` — histórico que agrega consultas (agregado)

Separar conceitos evita misturar identidade com eventos.

---

### Exemplo 3 — Banco: dinheiro como número

**Errado:**
```text
conta.saldo = 100.50
conta.saldo = conta.saldo - 50.25  // risco de arredondamento
```

**Melhor:**
```text
class Dinheiro {
    valor: number
    moeda: Moeda
    
    subtrair(outro: Dinheiro): Dinheiro
    // não permite subtrair moedas diferentes
}
```

`Dinheiro` é um Value Object que encapsula a regra.

---

## 4. Casos de Borda

### Quando o "erro" é aceitável

Nem todo atalho é um erro. Em protótipos descartáveis ou spikes de exploração, um modelo simplificado pode ser intencional. O problema é quando o protótipo vira produção sem revisão.

### Domínios muito novos ou instáveis

Em negócios que ainda estão se definindo, o modelo vai mudar muito. Nesse caso, **under-modeling consciente** pode ser estratégia — desde que você saiba que está adiando decisões, não ignorando o domínio.

### Legado sem opção de refatorar

Às vezes você herda um modelo ruim e não pode reescrever. A saída é criar uma **Anti-Corruption Layer** (você verá isso no Módulo 10) para proteger novos modelos do legado.

### Especialistas discordam entre si

Quando dois especialistas descrevem o domínio de formas diferentes, o erro não é do modelador — mas ignorar o conflito é. Documente a ambiguidade e busque resolução antes de codificar.

---

## 5. Erros Comuns (de quem está aprendendo)

| Erro do aprendiz | Por que acontece | Como evitar |
|------------------|------------------|-------------|
| Copiar modelos de tutoriais | Parecem "corretos" | Adapte ao *seu* domínio |
| Focar em diagramas UML perfeitos | Diagrama ≠ modelo | Valide com cenários reais |
| Assumir que CRUD = domínio | CRUD é técnico | Pergunte sobre regras e exceções |
| Não documentar decisões | Parece perda de tempo | Registre o *porquê* de cada conceito |
| Ter medo de refatorar o modelo | Parece arriscado | Modelos evoluem — isso é normal |

---

## 6. Boas Práticas

1. **Valide cedo** — mostre o modelo a especialistas antes de implementar.
2. **Use a linguagem do domínio** — nomes de classes devem soar naturais para quem entende o negócio.
3. **Modele comportamento, não só dados** — pergunte *"o que esse conceito faz?"*.
4. **Comece simples** — adicione complexidade só quando a necessidade aparecer.
5. **Mantenha um glossário** — resolva ambiguidades de termos.
6. **Teste com cenários** — *"E se o cliente cancelar após o pagamento?"*
7. **Revise periodicamente** — modelos envelhecem; o negócio muda.
8. **Separe domínio de infraestrutura** — persistência, UI e mensageria ficam fora do núcleo.

---

## 7. Resumo da Aula

- Erros de modelagem embutem interpretações erradas do negócio no software.
- Os erros mais frequentes: modelar tecnologia, modelo anêmico, confundir entidade/valor, agregados grandes, ignorar conhecimento implícito, linguagem inconsistente, modelar processo em vez de domínio, over/under-engineering e não validar com especialistas.
- Um bom modelo usa a linguagem do domínio, encapsula comportamento e é validado com quem entende o negócio.
- Modelos evoluem — errar faz parte, desde que você detecte e corrija cedo.

---

## 8. Exercício

**Cenário:** você está modelando um sistema de biblioteca. O especialista diz:

> *"Quando um usuário reserva um livro, ele fica 'reservado' por 3 dias. Se não retirar, volta para 'disponível'. Usuários com mais de 3 livros atrasados não podem reservar."*

**Sua tarefa:**

1. Identifique **pelo menos 3 erros de modelagem** que alguém poderia cometer nesse cenário.
2. Para cada erro, explique **por que é problemático** e **como modelar corretamente**.
3. Liste os **conceitos de domínio** que você identificaria (não precisa implementar código).

---

## Resposta do Exercício

### 1. Três erros de modelagem (e como corrigir)

#### Erro 1 — Colocar o status só no `Livro`

**Modelagem errada:**
```text
class Livro {
    titulo: string
    status: "disponivel" | "reservado" | "emprestado"
}
```

**Por que é problemático:** um livro físico pode existir em várias cópias. Duas reservas diferentes não podem disputar um único `status` no título. Além disso, "reservado por 3 dias para o usuário X" é informação da **reserva**, não do livro em abstrato.

**Como modelar corretamente:**
- `Livro` (ou `Exemplar`/`Cópia`) — a unidade física que circula
- `Reserva` — entidade com prazo, usuário e exemplar/título reservado
- O exemplar pode refletir disponibilidade, mas a regra dos 3 dias pertence à reserva

---

#### Erro 2 — Tratar "usuário" e "empréstimo" como a mesma coisa

**Modelagem errada:**
```text
class Usuario {
    livrosAtrasados: number
    podeReservar(): boolean
}
```

**Por que é problemático:** "mais de 3 livros atrasados" não é um atributo fixo do usuário — deriva de **empréstimos** com data de devolução vencida. Se você guardar só um número, ele fica inconsistente quando um livro é devolvido ou quando o prazo muda.

**Como modelar corretamente:**
- `Usuario` — identidade do associado
- `Emprestimo` — entidade com data de devolução prevista e status (`ativo`, `devolvido`, `atrasado`)
- A regra "não pode reservar se tem mais de 3 atrasados" vira comportamento de domínio que **consulta empréstimos**, não um contador solto

```text
class Usuario {
    emprestimos: Emprestimo[]
    
    quantidadeEmprestimosAtrasados(): number
    podeReservar(): boolean  // usa a contagem real
}
```

---

#### Erro 3 — Implementar o prazo de 3 dias só com um `setTimeout` ou job técnico, sem conceito de domínio

**Modelagem errada:**
```text
class ReservaService {
    criarReserva(usuario, livro) {
        // agenda job para daqui 3 dias
    }
}
```

**Por que é problemático:** a regra "fica reservado por 3 dias" é regra de **negócio**, não detalhe de infraestrutura. Sem `dataExpiracao` (ou equivalente) no modelo, fica difícil explicar ao especialista, testar cenários ("e se for feriado?") e tratar exceções.

**Como modelar corretamente:**
```text
class Reserva {
    usuario: Usuario
    exemplar: Exemplar
    dataCriacao: Data
    dataExpiracao: Data  // criacao + 3 dias
    
    estaExpirada(agora: Data): boolean
    cancelarPorExpiracao(): void
    confirmarRetirada(): void
}
```

O job em background apenas **dispara** a verificação; a regra de expiração fica no domínio.

---

#### Erro bônus — Modelo anêmico com tudo no `ReservaService`

**Modelagem errada:**
```text
class Reserva { usuarioId, livroId, data }
class ReservaService {
    criar(), expirar(), validarAtrasos()
}
```

**Por que é problemático:** invariantes espalhadas ("usuário com 3+ atrasados não reserva", "só expira se não retirou") ficam num serviço gigante, difíceis de testar e de evoluir.

**Como modelar corretamente:** cada conceito carrega sua responsabilidade — `Reserva` valida seu ciclo de vida; `Usuario` sabe se pode reservar; `Exemplar` sabe se está disponível para reserva.

---

### 2. Conceitos de domínio identificados

| Conceito | Tipo provável | Responsabilidade |
|----------|---------------|------------------|
| **Usuário** (Associado) | Entidade | Identidade; elegibilidade para reservar |
| **Livro** (Título) | Entidade ou catálogo | Obra bibliográfica (pode ter várias cópias) |
| **Exemplar** (Cópia) | Entidade | Unidade física que circula |
| **Reserva** | Entidade | Garantir exemplar por prazo limitado (3 dias) |
| **Empréstimo** | Entidade | Controle de retirada e devolução |
| **Prazo / Período** | Value Object | 3 dias de reserva; datas de vencimento |
| **Status da Reserva** | Value Object ou enum de domínio | `ativa`, `expirada`, `concluída` (retirada) |
| **Status do Exemplar** | Value Object | `disponível`, `reservado`, `emprestado` |
| **Política de Reserva** | Domain Service ou Policy | "Usuário com >3 empréstimos atrasados não pode reservar" |

---

### 3. Cenários que o modelo deve cobrir

1. Usuário reserva → exemplar fica indisponível por 3 dias
2. Usuário retira dentro do prazo → reserva concluída, vira empréstimo
3. Prazo expira sem retirada → reserva cancelada, exemplar volta a disponível
4. Usuário com 4 empréstimos atrasados tenta reservar → operação rejeitada
5. Usuário devolve livro atrasado → contagem de atrasados diminui; pode voltar a reservar

---

### Resumo da resposta

Os erros mais prováveis nesse cenário são: **misturar livro com exemplar**, **guardar regras derivadas como atributos fixos** e **delegar regras de negócio à infraestrutura**. O modelo saudável separa **quem** (usuário), **o quê** (exemplar), **o evento** (reserva/empréstimo) e **as regras** (prazo, limite de atrasos) em conceitos distintos com comportamento próprio.

---

## Conteúdo Extra da Aula e do Exercício

### Pergunta

Respondendo a uma questão: digamos que os valores são textos, existe uma validação simples como lowercase ou uppercase. Nesse caso, mesmo se tratando apenas de uma sequência de estados que podem variar, caso não exista uma regra de transição, nesse caso se aplicaria VO? Ou apenas enum? E se existisse regra de transição, como melhor ficaria nesse caso?

### Resposta

Depende menos do **formato** (texto, lowercase, etc.) e mais do que você quer **proteger** e **onde a regra vive**.

#### Cenário 1: só validação de formato, sem regra de transição

**Exemplo:** status pode ser `criado`, `pago`, `enviado` — sempre lowercase, conjunto fechado, qualquer transição é aceita no código.

```text
// qualquer mudança é permitida
pedido.status = "pago"
pedido.status = "enviado"
pedido.status = "criado"  // volta sem problema
```

**Nesse caso: enum (ou enum + validação na borda) costuma bastar.**

Por quê:
- Não há regra de negócio sobre *como* mudar
- Só precisa garantir que o valor é um dos permitidos
- Lowercase é regra de **formato**, não de domínio rico

**Opção A — Enum simples (mais comum):**
```text
enum StatusPedido {
    CRIADO,
    PAGO,
    ENVIADO
}
```

**Opção B — VO fino só para validar formato:**
```text
class StatusPedido {
    valor: string  // sempre lowercase, só valores permitidos

    criar(texto: string): StatusPedido
    // rejeita "PAGO", "invalido", etc.
}
```

O VO aqui funciona como **tipo seguro** — não como modelagem rica. É um "enum com validação extra".

**Quando o VO fino vale a pena mesmo sem transição:**
- Valor vem de API/banco como string e você quer **uma única porta de entrada**
- Regra de formato não é trivial (trim, normalização, alias)
- Mesmo conjunto fechado, mas persistido como texto e você quer evitar `status == "pago"` espalhado

**Quando enum basta:**
- Conjunto fixo e estável
- Validação é só "está na lista?"
- Ninguém vai colocar lógica em cima do status tão cedo

**Resumo cenário 1:** sem regra de transição → **prefira enum**. Use VO fino só se a validação/normalização de texto for importante ou se strings externas entram no sistema.

---

#### Cenário 2: existe regra de transição

**Exemplo:**
- `criado` → pode ir para `pago` ou `cancelado`
- `pago` → só pode ir para `enviado`
- `enviado` → terminal (não volta)
- `cancelado` → terminal

Aqui **enum sozinho deixa de ser suficiente**, porque a regra não é "qual valor é válido", e sim **"de qual para qual"**.

**Opção recomendada: Value Object de estado com transição**

```text
class StatusPedido {
    valor: "criado" | "pago" | "enviado" | "cancelado"

    podeTransicionarPara(proximo: StatusPedido): boolean
    transicionarPara(proximo: StatusPedido): StatusPedido
}
```

Uso:
```text
status = status.transicionarPara(StatusPedido.pago())
// lança erro se transição inválida
```

A validação lowercase fica no factory (`criar` / `fromString`). As transições ficam no próprio tipo.

**VO + mapa de transições (quando há vários estados):**

```text
class StatusPedido {
    private valor: string

    private static TRANSICOES = {
        criado:    ["pago", "cancelado"],
        pago:      ["enviado"],
        enviado:   [],
        cancelado: []
    }

    podeTransicionarPara(proximo: StatusPedido): boolean
    transicionarPara(proximo: StatusPedido): StatusPedido
}
```

Vantagens:
- Regras em um lugar
- Fácil de testar
- Fácil de mostrar para especialista ("de criado posso ir para...")

**Cada estado com comportamento próprio (quando regras mudam conforme o estado):**

```text
interface StatusPedido {
    podePagar(): boolean
    podeCancelar(): boolean
    pagar(): StatusPedido
    cancelar(): StatusPedido
}

class Criado implements StatusPedido { ... }
class Pago implements StatusPedido { ... }
```

Use quando cada estado tem ações diferentes e muitos `if (status == X)` pelo código. Para sequência simples de estados, **VO + mapa de transições** costuma ser o melhor custo/benefício.

---

#### Comparando os dois cenários

| Aspecto | Sem regra de transição | Com regra de transição |
|---------|------------------------|-------------------------|
| **Enum** | ✅ Boa escolha | ⚠️ Insuficiente sozinho |
| **VO fino** | ✅ Opcional (validação) | ✅ Boa escolha |
| **VO + transições** | Over-engineering | ✅ Recomendado |
| **State pattern** | Over-engineering | ✅ Se regras por estado forem grandes |

---

#### Sobre "sequência de estados que podem variar"

Se **os estados podem variar** (negócio adiciona novos com frequência):

- **Enum rígido** vira problema — cada estado novo exige mudança de código em vários pontos
- **VO com conjunto configurável** ou catálogo de domínio pode ser melhor

```text
class StatusPedido {
    codigo: string  // validado contra catálogo
    // transições vêm de configuração ou tabela de domínio
}
```

Se a sequência é **fixa e conhecida** (`criado → pago → enviado`), enum ou VO fechado funcionam bem.

---

#### Regra prática

```
Validação só de texto (lowercase, lista fechada)
+ sem regra de transição
→ ENUM (ou VO fino se strings externas preocupam)

Validação de texto
+ regra de transição
→ VALUE OBJECT com transicionarPara() / podeTransicionarPara()

Regra de transição + comportamento diferente por estado
→ VO com mapa de transições, ou State pattern se crescer
```

---

#### Exemplo aplicado — biblioteca (exercício da aula)

| Conceito | Escolha | Por quê |
|----------|---------|---------|
| `StatusExemplar` (disponível/reservado/emprestado) | **Value Object** | Afeta regras de reserva e empréstimo |
| `TipoNotificacao` (email/sms) | **Enum** | Só canal de entrega |
| `PrazoReserva` (3 dias) | **Value Object** | Tem cálculo de expiração |
| `CategoriaUsuario` (normal/professor) | **Value Object** | Professor tem prazo diferente — há regra |

**Sem transição modelada** (só registrar):
```text
enum StatusExemplar { DISPONIVEL, RESERVADO, EMPRESTADO }
```
Aceitável se qualquer mudança é feita por serviço externo sem invariante clara.

**Com transição** (regra real):
```text
disponivel → reservado → emprestado → disponivel
reservado → disponivel (expirou)
```

Aqui **VO com transições**:
```text
class StatusExemplar {
    transicionarPara(proximo): StatusExemplar
}
```

A entidade `Exemplar` ou `Reserva` chama essa transição — não seta string direto.

---

#### Resumo

1. **Só texto validado, sem regra de mudança** → **enum** (VO fino só se quiser blindagem contra strings inválidas).
2. **Com regra de transição** → **não use enum sozinho**; use **VO** que encapsula transições.
3. **Transição simples** → VO + mapa de estados permitidos.
4. **Muito comportamento por estado** → State pattern.
5. **Estados que mudam com frequência no negócio** → evite enum fixo; pense em catálogo configurável.
