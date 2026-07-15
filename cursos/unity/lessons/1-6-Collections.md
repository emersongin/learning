---
module_number: 1
lesson_in_module: 6
lesson_number: 1-6
lesson_name: Collections
captured_date: 2026-07-15
course: unity
---

# Lição 1.6 — Collections

**Tópico 1:** Fundamentos de C# para Programadores  
**Objetivo:** Gerenciar dados (crucial para deck)  
**Pré-requisito:** Lição 1.5 — Interfaces e polimorfismo

---

## 1. Introdução

Na aula anterior você usou `List<IPlayable>` para tratar criaturas, feitiços e armadilhas pelo mesmo contrato. Agora vamos aprofundar exatamente isso: **como organizar e manipular coleções de dados em C#** — o alicerce do deck, da mão e do campo.

Nesta aula você vai aprender:

- Arrays: tamanho fixo, acesso por índice
- `List<T>`: coleção dinâmica (a mais usada no dia a dia)
- `Dictionary<TKey, TValue>`: busca por chave
- Quando usar cada uma e como iterar com segurança

**Por que importa?** No card game, quase tudo é coleção: deck (40–60 cartas), mão (até N), campo (slots), descarte, lookup de carta por ID vindo do WebSocket.

**Onde usa no projeto?** Embaralhar e comprar (`List`), localizar carta pelo ID do servidor (`Dictionary`), e atravessar a mão com `foreach` / loops — base do Tópico 6 (gerenciamento de deck).

---

## 2. Teoria

### 2.1 O problema

Com variáveis soltas (`card1`, `card2`…) não dá para embaralhar, comprar a “primeira”, ou achar pelo ID do servidor. Collections agrupam muitos itens sob uma única referência.

### 2.2 Array — tamanho fixo

```csharp
string[] zones = { "deck", "hand", "field", "graveyard" };
int[] manaCurve = new int[8]; // índices 0–7

Console.WriteLine(zones[0]); // "deck"
manaCurve[3] = 5;
```

- Índice começa em **0**
- Tamanho **não muda** depois de criado (`zones.Length`)
- Útil quando o tamanho é conhecido e estável (slots do campo, curva de mana)

Comparação rápida: em TypeScript, `string[]` é dinâmico; em C#, `string[]` é fixo. O equivalente dinâmico do TS é `List<T>`.

### 2.3 `List<T>` — o cavalo de batalha

```csharp
List<string> hand = new List<string>();
hand.Add("Goblin");
hand.Add("Fireball");
hand.Remove("Goblin");
hand.RemoveAt(0);          // remove pelo índice
int count = hand.Count;    // Count, não Length
string first = hand[0];
```

Operações essenciais:

| Método | Efeito |
|--------|--------|
| `Add(item)` | adiciona no fim |
| `Insert(i, item)` | insere na posição `i` |
| `Remove(item)` | remove a primeira ocorrência |
| `RemoveAt(i)` | remove pelo índice |
| `Clear()` | esvazia |
| `Contains(item)` | verifica presença |
| `IndexOf(item)` | posição ou `-1` |

Por que `List` e não array para o deck? Porque o deck **muda o tempo todo** (comprar, descartar, embaralhar).

### 2.4 `Dictionary<TKey, TValue>` — busca por chave

Quando o servidor manda `"cardId": "card_042"`, você precisa achar a carta rápido — não varrer a mão inteira.

```csharp
Dictionary<string, string> cardsById = new Dictionary<string, string>();
cardsById["card_001"] = "Goblin";
cardsById["card_002"] = "Fireball";

string name = cardsById["card_001"]; // "Goblin"
bool exists = cardsById.ContainsKey("card_003"); // false
```

Acesso seguro (evita exceção se a chave não existir):

```csharp
if (cardsById.TryGetValue("card_002", out string cardName))
{
    Console.WriteLine(cardName);
}
```

Analogias: `Map` em TypeScript / Go (`map[string]string`). Em C# o tipo é `Dictionary<TKey, TValue>`.

### 2.5 Iteração

```csharp
// Array ou List
foreach (string card in hand)
{
    Console.WriteLine(card);
}

// Dictionary — KeyValuePair
foreach (KeyValuePair<string, string> pair in cardsById)
{
    Console.WriteLine($"{pair.Key}: {pair.Value}");
}

// Ou com deconstrução
foreach (var (id, cardName) in cardsById)
{
    Console.WriteLine($"{id}: {cardName}");
}
```

`for` com índice quando você precisa da posição (embaralhar, trocar duas cartas):

```csharp
for (int i = 0; i < hand.Count; i++)
{
    Console.WriteLine($"{i}: {hand[i]}");
}
```

### 2.6 Arrays × Lists × Dictionaries — regra prática

| Situação | Escolha |
|----------|---------|
| Tamanho fixo e conhecido | Array |
| Lista que cresce/diminui (mão, deck, descarte) | `List<T>` |
| Busca frequente por ID/chave | `Dictionary<TKey, TValue>` |

No MVP: deck/mão/campo como `List<Card>` (ou `List<IPlayable>`); catálogo ou cache por ID do servidor como `Dictionary<string, Card>`.

---

## 3. Exemplos Simples

### Exemplo 1 — Mão com `List`

```csharp
List<string> hand = new List<string> { "Goblin", "Fireball", "Shield" };

hand.Add("Trap");
hand.Remove("Goblin");

foreach (string card in hand)
{
    Console.WriteLine($"Na mão: {card}");
}
```

### Exemplo 2 — Embaralhar um deck (Fisher–Yates simplificado)

```csharp
void Shuffle(List<string> deck)
{
    Random rng = new Random();
    for (int i = deck.Count - 1; i > 0; i--)
    {
        int j = rng.Next(i + 1);
        string temp = deck[i];
        deck[i] = deck[j];
        deck[j] = temp;
    }
}
```

`List` permite trocar elementos por índice — essencial para embaralhar.

### Exemplo 3 — Lookup por ID (mensagem do servidor)

```csharp
Dictionary<string, int> attackById = new Dictionary<string, int>
{
    ["c1"] = 2,
    ["c2"] = 5,
    ["c3"] = 1
};

string incomingId = "c2"; // veio do WebSocket
if (attackById.TryGetValue(incomingId, out int attack))
{
    Console.WriteLine($"Ataque da carta: {attack}");
}
```

### Exemplo 4 — Combinando com a Lição 1.5

```csharp
List<IPlayable> hand = new List<IPlayable>();
// hand.Add(new CreatureCard { ... });
// hand.Add(new SpellCard { ... });

Dictionary<string, IPlayable> byId = new Dictionary<string, IPlayable>();
// byId["card_001"] = hand[0];
```

Collections + interfaces = mão heterogênea com busca por ID.

---

## 4. Casos de Borda

**Índice fora do intervalo**  
`hand[10]` com 3 itens → `ArgumentOutOfRangeException`. Sempre confira `Count` / `Length`.

**Modificar lista durante `foreach`**  
`hand.Remove(...)` dentro de `foreach (var c in hand)` → exceção. Alternativas: `for` de trás para frente, ou coletar IDs e remover depois.

**Chave duplicada no Dictionary**  
`dict.Add("c1", x)` quando `"c1"` já existe → exceção. `dict["c1"] = x` sobrescreve. Prefira `TryAdd` ou checar `ContainsKey`.

**Chave inexistente**  
`dict["missing"]` → `KeyNotFoundException`. Use `TryGetValue` ou `ContainsKey`.

**Array vs List na API**  
Métodos internos costumam usar `List<T>`. Arrays aparecem mais em APIs de baixo nível ou buffers de tamanho fixo.

**`null` dentro da coleção**  
`List<Card>` aceita `null` (referência). `hand.Add(null)` depois `hand[0].Play()` → `NullReferenceException`. Valide ao inserir ou ao iterar.

---

## 5. Erros Comuns

1. **Usar `Length` em `List`** — em `List` é `Count`; `Length` é de array.
2. **Array quando a lista muda** — recriar array a cada compra/descarte é frágil; use `List`.
3. **Buscar com loop em vez de Dictionary** — para IDs do servidor, `Dictionary` é o caminho.
4. **Assumir ordem no Dictionary** — não dependa da ordem de inserção para lógica de jogo (use `List` quando a ordem importa: topo do deck, ordem da mão).
5. **Comparar com `==` listas inteiras** — duas `List` com o mesmo conteúdo não são iguais por referência; compare elementos ou use helpers adequados.

---

## 6. Boas Práticas

- **Liste o tipo concreto na criação, abstraia na API:** `List<IPlayable> hand` (já visto na 1.5).
- **Dictionary para ID → objeto** vindo da rede.
- **Não exponha a lista interna sem controle** — se outro código fizer `deck.Clear()`, o estado quebra. Mais adiante: encapsular (devolver cópia ou `IReadOnlyList`).
- **Prefira `TryGetValue`** a indexador + `try/catch`.
- **Nomeie pelo domínio:** `deck`, `hand`, `field`, `cardsById` — não `list1`, `dict2`.

---

## 7. Resumo

- **Array** → tamanho fixo, acesso por índice
- **`List<T>`** → tamanho dinâmico; deck, mão, descarte
- **`Dictionary<TKey,TValue>`** → busca por chave (ID do servidor)
- **`Count`** em List/Dictionary; **`Length`** em array
- Não modifique a coleção durante `foreach`
- Use `TryGetValue` para acesso seguro
- Collections + interfaces = base do modelo do card game

---

## 8. Exercício

Modele o núcleo de um **deck manager** em C# puro (sem Unity):

1. Uma classe `Card` com `string Id`, `string Name`, `int ManaCost`.
2. Uma classe `DeckManager` com:
   - `List<Card> deck`
   - `List<Card> hand`
   - `Dictionary<string, Card> cardsById`
3. Métodos:
   - `void AddToDeck(Card card)` — adiciona ao deck **e** registra em `cardsById`
   - `void Shuffle()` — embaralha o deck (pode usar a ideia do Exemplo 2)
   - `Card Draw()` — remove a **primeira** carta do deck, adiciona à mão, retorna a carta (se o deck estiver vazio, retorne `null` ou trate de forma clara)
   - `Card FindById(string id)` — busca em `cardsById` com `TryGetValue`
   - `void PrintState()` — imprime quantas cartas há no deck e na mão, e os nomes da mão
4. No `Main` (ou equivalente): crie 5 cartas, adicione ao deck, embaralhe, compre 3, busque uma pelo Id e chame `PrintState()`.

Só o conteúdo desta aula (+ classes básicas das aulas anteriores).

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
    public List<Card> hand = new List<Card>();
    public Dictionary<string, Card> cardsById = new Dictionary<string, Card>();

    public void AddToDeck(Card card)
    {
        deck.Add(card);
        cardsById[card.Id] = card;
    }

    public void Shuffle()
    {
        Random rng = new Random();
        for (int i = deck.Count - 1; i > 0; i--)
        {
            int j = rng.Next(i + 1);
            Card temp = deck[i];
            deck[i] = deck[j];
            deck[j] = temp;
        }
    }

    public Card Draw()
    {
        if (deck.Count == 0)
        {
            Console.WriteLine("Deck vazio!");
            return null;
        }

        Card drawn = deck[0];
        deck.RemoveAt(0);
        hand.Add(drawn);
        return drawn;
    }

    public Card FindById(string id)
    {
        if (cardsById.TryGetValue(id, out Card card))
        {
            return card;
        }

        return null;
    }

    public void PrintState()
    {
        Console.WriteLine($"Deck: {deck.Count} | Mão: {hand.Count}");
        foreach (Card card in hand)
        {
            Console.WriteLine($"- {card.Name} ({card.Id})");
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
        manager.AddToDeck(new Card { Id = "c3", Name = "Shield", ManaCost = 2 });
        manager.AddToDeck(new Card { Id = "c4", Name = "Trap", ManaCost = 3 });
        manager.AddToDeck(new Card { Id = "c5", Name = "Dragon", ManaCost = 7 });

        manager.Shuffle();

        manager.Draw();
        manager.Draw();
        manager.Draw();

        Card found = manager.FindById("c2");
        if (found != null)
        {
            Console.WriteLine($"Encontrada: {found.Name}");
        }

        manager.PrintState();
    }
}
```

**Pontos-chave da solução:**

- `AddToDeck` mantém `deck` e `cardsById` sincronizados
- `Shuffle` troca elementos por índice (Fisher–Yates)
- `Draw` usa `RemoveAt(0)` — a primeira carta é o topo
- `FindById` usa `TryGetValue` (acesso seguro)
- Deck vazio é tratado sem lançar índice inválido
