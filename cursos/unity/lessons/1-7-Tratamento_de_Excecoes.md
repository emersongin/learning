---
module_number: 1
lesson_in_module: 7
lesson_number: 1-7
lesson_name: Tratamento de Exceções
captured_date: 2026-07-15
course: unity
---

# Lição 1.7 — Tratamento de exceções

**Tópico 1:** Fundamentos de C# para Programadores  
**Objetivo:** Capturar e lidar com erros  
**Pré-requisito:** Lição 1.6 — Collections

---

## 1. Introdução

Na aula anterior você viu exceções “de passagem” — índice fora do intervalo, chave inexistente no `Dictionary`, `null` na lista. Agora vamos tratar **como capturar e lidar com erros de forma consciente** em C#.

Nesta aula você vai aprender:

- O que é uma exceção e por que ela interrompe o fluxo
- `try` / `catch` / `finally`
- Exceções comuns (`NullReferenceException`, `ArgumentException`, `KeyNotFoundException`, etc.)
- Quando **lançar** (`throw`) e quando **evitar** exceção no lugar de validação

**Por que importa?** No card game e no WebSocket, coisas falham: deck vazio, JSON inválido, carta inexistente, conexão caída. Sem tratamento, o jogo trava; com tratamento ruim, erros somem sem pista.

**Onde usa no projeto?** Compra de carta, lookup por ID, parse de mensagem do servidor, e qualquer caminho onde “falha” é esperável — base também para a próxima aula de async/await e networking.

---

## 2. Teoria

### 2.1 O problema

Sem tratamento, um erro encerra o programa:

```csharp
List<string> hand = new List<string>();
Console.WriteLine(hand[0]); // ArgumentOutOfRangeException — e para aqui
```

Você precisa decidir: **recuperar**, **mostrar mensagem**, ou **propagar** com contexto.

### 2.2 Exceção = sinal de erro excepcional

Em C#, erros são objetos que “sobem” a pilha de chamadas até alguém capturar (ou o app cair).

Comparação rápida com o que você já conhece:

| Go | C# (ideia) |
|----|------------|
| `err != nil` retorno | muitas vezes `try/catch` ou validação sem exceção |
| panic | exceção não tratada |

Em TypeScript: parecido com `try/catch`, mas em C# as exceções são tipadas (`Exception` e subclasses).

### 2.3 `try` / `catch` / `finally`

```csharp
try
{
    // código que pode falhar
}
catch (ArgumentOutOfRangeException ex)
{
    // trata esse tipo específico
    Console.WriteLine(ex.Message);
}
finally
{
    // sempre roda (sucesso ou erro) — útil para limpeza
}
```

- **`try`:** onde o risco está
- **`catch`:** o que fazer se der errado (pode ter vários, do mais específico ao mais genérico)
- **`finally`:** limpeza garantida (fechar recurso, log mínimo, etc.)

### 2.4 Tipos comuns (os que você já “encontrou” na 1.6)

| Exceção | Quando aparece |
|---------|----------------|
| `ArgumentOutOfRangeException` | índice inválido em `List`/array |
| `KeyNotFoundException` | `dict["chave"]` sem a chave |
| `NullReferenceException` | chamar método/propriedade em `null` |
| `ArgumentException` / `ArgumentNullException` | argumento inválido ou nulo |
| `InvalidOperationException` | operação inválida no estado atual |

Todas herdam de `Exception`. Você pode capturar a base, mas **prefira o tipo específico** quando souber o que esperar.

### 2.5 Lançar com `throw`

Às vezes **você** sinaliza o erro:

```csharp
Card Draw(List<Card> deck)
{
    if (deck == null)
        throw new ArgumentNullException(nameof(deck));

    if (deck.Count == 0)
        throw new InvalidOperationException("Não é possível comprar: deck vazio.");

    Card card = deck[0];
    deck.RemoveAt(0);
    return card;
}
```

`nameof(deck)` evita string mágica errada se renomear o parâmetro.

### 2.6 Validação vs exceção (regra prática)

Na aula 1.6 a boa prática era: preferir `TryGetValue` a indexador + `try/catch`.

Mesma ideia aqui:

| Situação | Preferência |
|----------|-------------|
| Caso comum / esperado (deck vazio, chave ausente) | validar com `if`, `TryGetValue`, retorno `null`/`bool` |
| Algo que **não deveria** acontecer (bug, contrato violado) | `throw` |
| Erro externo imprevisível (parse, I/O) | `try/catch` no limite da operação |

Exceção não é o substituto de um `if`.

---

## 3. Exemplos simples

### Exemplo 1 — Capturar índice inválido

```csharp
List<string> hand = new List<string> { "Goblin" };

try
{
    Console.WriteLine(hand[5]);
}
catch (ArgumentOutOfRangeException)
{
    Console.WriteLine("Índice inválido na mão.");
}
```

### Exemplo 2 — Vários `catch` (específico → genérico)

```csharp
Dictionary<string, string> cardsById = new Dictionary<string, string>
{
    ["c1"] = "Goblin"
};

try
{
    string name = cardsById["c99"]; // KeyNotFoundException
    Console.WriteLine(name.Length);
}
catch (KeyNotFoundException)
{
    Console.WriteLine("Carta não encontrada no catálogo.");
}
catch (Exception ex)
{
    Console.WriteLine($"Erro inesperado: {ex.Message}");
}
```

### Exemplo 3 — Preferir validação a `try/catch` (eco da 1.6)

```csharp
// Frágil: usa exceção como fluxo normal
try
{
    string name = cardsById[id];
    Console.WriteLine(name);
}
catch (KeyNotFoundException)
{
    Console.WriteLine("Não encontrada");
}

// Melhor: fluxo esperado sem exceção
if (cardsById.TryGetValue(id, out string cardName))
{
    Console.WriteLine(cardName);
}
else
{
    Console.WriteLine("Não encontrada");
}
```

### Exemplo 4 — `finally` sempre executa

```csharp
bool busy = true;
try
{
    // simula ação de jogar carta
    throw new InvalidOperationException("Mana insuficiente.");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    busy = false; // liberar estado mesmo se falhou
}
```

---

## 4. Casos de borda

**`catch (Exception)` engole tudo**  
Captura qualquer erro, inclusive bugs que você *queria* ver. Use no “limite” (UI, handler de mensagem) e registre o erro; evita engolir no miolo da lógica.

**Re-lançar**  
Às vezes você loga e repropaga:

```csharp
catch (Exception ex)
{
    Console.WriteLine($"Log: {ex.Message}");
    throw; // preserva o stack trace — melhor que throw ex;
}
```

**Exceção dentro de `catch`/`finally`**  
Se o `catch` lançar outra exceção, a original pode se perder do ponto de vista do chamador. Mantenha o `catch` simples.

**Deck vazio: `null` ou exceção?**  
Na 1.6 o `Draw` retornou `null`. Isso é válido para “caso esperado”. `throw` faz sentido se a API promete “sempre há carta” e vazio é bug de estado.

**Mensagem do servidor inválida**  
Parse JSON / campos faltando: típico candidato a `try/catch` na borda da rede — não no interior do motor de regras.

---

## 5. Erros comuns

1. **Usar `try/catch` no lugar de `if`** — índice e chave ausente quase sempre se resolvem com validação.
2. **`catch` vazio** — o erro some; o bug fica impossível de achar.
3. **Capturar só `Exception` em todo lugar** — mascara a causa real.
4. **`throw ex;` em vez de `throw;`** — pode resetar o stack trace e dificultar o debug.
5. **Mensagens inúteis** — `"erro"` não ajuda; diga o contexto (`deck vazio`, `id c99 ausente`).

---

## 6. Boas práticas

- **Valide o esperado; reserve exceção para o inesperado.**
- **Capte o tipo mais específico possível.**
- **Trate na borda** (entrada do jogador, mensagem WebSocket), não em cada método miúdo.
- **Inclua contexto no `throw`** (`InvalidOperationException` com mensagem clara).
- **Continue preferindo `TryGetValue` / checagem de `Count`** — a 1.6 já apontava o caminho.
- **`finally` (ou `using`, depois) para limpeza** — estado “ocupado”, locks conceituais, flags.

---

## 7. Resumo

- Exceção interrompe o fluxo até um `catch` (ou o app falhar)
- `try` / `catch` / `finally` estruturam recuperação e limpeza
- Tipos específicos ajudam a reagir certo
- `throw` comunica contrato violado ou estado inválido
- Caso esperado → validação; caso excepcional → exceção
- Não engula erros em silêncio

---

## 8. Exercício

Em C# puro (sem Unity), evolua a ideia do `DeckManager` da aula passada com foco em **exceções**:

1. Classe `Card` com `Id`, `Name`, `ManaCost`.
2. Classe `DeckManager` com `List<Card> deck` e `Dictionary<string, Card> cardsById`.
3. Métodos:
   - `void AddToDeck(Card card)` — se `card` for `null`, lance `ArgumentNullException`; se `Id` for nulo/vazio, lance `ArgumentException`; caso ok, adicione ao deck e ao dicionário.
   - `Card Draw()` — se o deck estiver vazio, lance `InvalidOperationException` com mensagem clara; senão remova a primeira carta e retorne.
   - `Card GetById(string id)` — use o indexador do dicionário **dentro de try/catch**: se a chave não existir, capture `KeyNotFoundException` e relance como `ArgumentException` com mensagem `"Carta não encontrada: {id}"` (use `throw new ArgumentException(..., ex)` para encadear a causa).
4. No `Main`:  
   - adicione 2 cartas válidas;  
   - tente `AddToDeck(null)` e capture a exceção imprimindo a mensagem;  
   - compre as 2 cartas;  
   - tente `Draw()` de novo e capture `InvalidOperationException`;  
   - tente `GetById("sumido")` e capture `ArgumentException`.

Use só o conteúdo desta aula (+ classes/collections das anteriores).

---

## 9. Resposta do Exercício

```csharp
using System;
using System.Collections.Generic;

class Card
{
    public string Id { get; set; }
    public string Name { get; set; }
    public int ManaCost { get; set; }
}

class DeckManager
{
    public List<Card> deck = new List<Card>();
    public Dictionary<string, Card> cardsById = new Dictionary<string, Card>();

    public void AddToDeck(Card card)
    {
        if (card == null)
            throw new ArgumentNullException(nameof(card));

        if (string.IsNullOrEmpty(card.Id))
            throw new ArgumentException("Id da carta não pode ser nulo ou vazio.", nameof(card));

        deck.Add(card);
        cardsById[card.Id] = card;
    }

    public Card Draw()
    {
        if (deck.Count == 0)
            throw new InvalidOperationException("Não é possível comprar: deck vazio.");

        Card card = deck[0];
        deck.RemoveAt(0);
        return card;
    }

    public Card GetById(string id)
    {
        try
        {
            return cardsById[id];
        }
        catch (KeyNotFoundException ex)
        {
            throw new ArgumentException($"Carta não encontrada: {id}", nameof(id), ex);
        }
    }
}

class Program
{
    static void Main()
    {
        DeckManager manager = new DeckManager();

        manager.AddToDeck(new Card { Id = "c1", Name = "Goblin", ManaCost = 1 });
        manager.AddToDeck(new Card { Id = "c2", Name = "Fireball", ManaCost = 4 });

        try
        {
            manager.AddToDeck(null);
        }
        catch (ArgumentNullException ex)
        {
            Console.WriteLine(ex.Message);
        }

        manager.Draw();
        manager.Draw();

        try
        {
            manager.Draw();
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine(ex.Message);
        }

        try
        {
            manager.GetById("sumido");
        }
        catch (ArgumentException ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

**Pontos-chave da solução:**

- `AddToDeck` valida `null` e `Id` antes de mutar estado
- `Draw` usa `InvalidOperationException` para deck vazio (contrato da API desta aula)
- `GetById` captura `KeyNotFoundException` e relança como `ArgumentException` encadeando a causa (`ex`)
- O `Main` demonstra captura específica de cada falha esperada no exercício
