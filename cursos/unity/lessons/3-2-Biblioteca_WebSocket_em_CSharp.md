---
module_number: 3
lesson_in_module: 2
lesson_number: 3-2
lesson_name: Biblioteca WebSocket em C#
captured_date: 2026-07-23
course: unity
---

# Lição 3.2 — Biblioteca WebSocket em C#

**Tópico 3:** Networking e WebSocket  
**Objetivo:** Integrar um cliente WebSocket no Unity  
**Pré-requisito:** Lição 3.1 — Conceitos de networking e WebSocket

---

## 1. Introdução

Na aula 3.1 você montou o mapa mental: servidor como verdade, mensagens tipadas (`PlayCard`, `CardPlayed`…), clique = intenção — não estado final. Também viu que rede é assíncrona (eco da 1.8).

Agora a pergunta prática: **com que API o Unity abre esse canal?**

Nesta aula você vai aprender:

- Quais opções existem em C# / Unity para WebSocket
- Por que `ClientWebSocket` é o ponto de partida no .NET
- Como encapsular a biblioteca num cliente fino (sem misturar com Prefabs/UI)
- O fluxo mínimo: conectar → enviar → receber → fechar — tudo com `async`/`await`

**Por que importa?** Sem uma biblioteca (e um wrapper), o contrato da 3.1 fica só no papel. Auth, JSON fino e reconexão vêm depois — primeiro você precisa de um **cliente que fale WebSocket**.

**Onde usa?** Em todo o resto do Tópico 3: conexão/auth (3.3), mensagens (3.4), eventos de conexão (3.5), sync e resiliência.

---

## 2. Teoria

### 2.1 O que “biblioteca WebSocket” significa aqui

Não é o protocolo (isso foi a 3.1). É o **código pronto** que:

1. Abre `ws://` / `wss://`
2. Faz o handshake
3. Expõe enviar / receber / fechar
4. Reporta erros de rede

No Unity você quase nunca “implementa WebSocket do zero”. Você **escolhe** uma API e **envolve** num serviço do jogo.

### 2.2 Opção nativa: `ClientWebSocket`

No .NET existe `System.Net.WebSockets.ClientWebSocket`:

| Método (ideia) | Papel |
|----------------|--------|
| `ConnectAsync(uri, …)` | Abre o canal |
| `SendAsync(…)` | Envia bytes/texto |
| `ReceiveAsync(…)` | Lê o próximo pedaço |
| `CloseAsync(…)` | Fecha de forma limpa |
| `State` | `None`, `Connecting`, `Open`, `CloseSent`… |

É a mesma família mental de `Task`/`await` da 1.8: I/O sem travar a thread “à moda antiga” (`Wait()` / `.Result`).

**Limite importante:** `ClientWebSocket` funciona bem em builds **standalone** (PC, etc.). Em **WebGL**, o navegador controla o WebSocket via JavaScript — a API nativa .NET **não** é o caminho. Para WebGL, o MVP costuma usar um pacote que abstrai nativo + JS. Nesta aula focamos no modelo com `ClientWebSocket` (e no wrapper); a escolha de plataforma entra como cuidado, não como deploy (Tópico 10).

### 2.3 Pacotes Unity (visão rápida)

| Caminho | Quando pensar nisso |
|---------|---------------------|
| `ClientWebSocket` direto | Aprender, protótipo desktop, entender a API |
| Pacote tipo NativeWebSocket (ou similar) | Precisar de **WebGL + desktop** com a mesma interface |
| Soluções “full networking” (Mirror, Netcode…) | Outro modelo (não é o foco deste plano: você já tem backend WebSocket) |

Para **este curso** (cliente Unity ↔ seu backend): biblioteca WebSocket + mensagens tipadas. Não trocar o backend por um stack de sync de engine.

### 2.4 Wrapper: o cliente do jogo, não o MonoBehaviour da carta

Na 2.4–2.8, `CardProxy` / `SceneBinder` cuidam da **cena**. Networking é outra camada:

```text
[Input] → intenção
    → GameWebSocketClient (biblioteca por baixo)
        → servidor
    ← mensagens tipadas
        → (mais tarde) aplicar no visual
```

O wrapper deve expor algo **simples** para o resto do jogo:

- `ConnectAsync(url)`
- `SendTextAsync(string)`
- `ReceiveTextAsync()` (ou callback/`Channel` — detalhes de fila na 3.4+)
- `CloseAsync()`
- talvez `IsConnected`

Por baixo: `ClientWebSocket` (ou o pacote). Por cima: o card game não precisa saber de buffers e `WebSocketMessageType`.

### 2.5 Receber é um loop — não um `GetComponent` no `Update`

Receber mensagem **não** é “chamar um método e pronto”. Enquanto o canal está aberto, alguém precisa **ficar lendo**:

```text
enquanto conectado:
    pedaço = await ReceiveAsync(...)
    juntar se a mensagem veio fragmentada
    quando Completa → entregar string/JSON para o jogo
```

Isso roda com `async`/`await` (1.8), **não** com `while` bloqueante dentro de `Update`. O `Update` continua livre para animar a mesa; a rede completa quando a `Task` completa.

### 2.6 O que esta aula **não** resolve (de propósito)

| Assunto | Aula |
|---------|------|
| Token / login no handshake | 3.3 |
| Serializar `PlayCard` em JSON de verdade | 3.4 |
| `OnOpen` / `OnClose` / reconnect | 3.5 / 3.7 |
| Aplicar `CardPlayed` no Prefab | 3.6 + depois |

Aqui o alvo é: **biblioteca integrada + cliente mínimo utilizável**.

---

## 3. Exemplos simples

### Exemplo A — conectar e mandar um texto (ilustração educacional)

```csharp
using System;
using System.Net.WebSockets;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

// Exemplo educacional — não é um cliente Unity completo
public class GameWebSocketClient
{
    private ClientWebSocket _ws = new ClientWebSocket();

    public async Task ConnectAsync(string url)
    {
        await _ws.ConnectAsync(new Uri(url), CancellationToken.None);
    }

    public async Task SendTextAsync(string text)
    {
        byte[] bytes = Encoding.UTF8.GetBytes(text);
        await _ws.SendAsync(
            new ArraySegment<byte>(bytes),
            WebSocketMessageType.Text,
            endOfMessage: true,
            CancellationToken.None);
    }
}
```

Ideia: o jogo chama `SendTextAsync("{\"type\":\"PlayCard\",...}")` — a biblioteca cuida dos bytes.

### Exemplo B — um receive “de uma mensagem” (simplificado)

```csharp
public async Task<string> ReceiveTextAsync()
{
    var buffer = new byte[4096];
    var result = await _ws.ReceiveAsync(
        new ArraySegment<byte>(buffer), CancellationToken.None);

    // Versão didática: assume mensagem curta e completa num único frame
    return Encoding.UTF8.GetString(buffer, 0, result.Count);
}
```

Na vida real mensagens podem vir **fragmentadas** (`EndOfMessage == false`) — ver casos extremos.

### Exemplo C — onde isso “mora” no Unity (só o encaixe)

```csharp
// Ilustração: MonoBehaviour dispara Connect, não implementa o protocolo
public class NetworkBootstrap : MonoBehaviour
{
    private GameWebSocketClient _client = new GameWebSocketClient();

    async void Start()
    {
        await _client.ConnectAsync("ws://localhost:8080/ws");
        // auth e loop de receive: aulas seguintes
    }
}
```

`async void` em event handlers Unity é um padrão delicado (exceções “somem” fácil) — suficiente para ilustrar o encaixe; o cliente de verdade tende a expor `Task` e um orquestrador mais cuidadoso depois.

---

## 4. Casos extremos

- **Mensagem maior que o buffer** / **fragmentada:** um único `ReceiveAsync` pode não trazer o JSON inteiro. O loop precisa juntar até `EndOfMessage`.
- **WebGL:** `ClientWebSocket` não é a solução; precisa de abstração JS. Planeje a interface do wrapper (`IGameSocket`) cedo se WebGL for alvo do MVP.
- **Conectar duas vezes no mesmo `ClientWebSocket`:** depois de fechado, em geral você **cria outra instância** — o objeto não é “reciclável” à vontade.
- **Fechar sem `CloseAsync`:** conexão fica zumbi no servidor; prefira fechar limpo quando sair da partida/menu.
- **Chamar API da Unity (Transform, Instantiate) na thread da rede:** em alguns caminhos de receive isso quebra. Por enquanto: receba no cliente; **aplique na main thread** mais tarde (fila — ideia para 3.4/3.6).

---

## 5. Erros comuns

1. **Usar `.Result` / `.Wait()` no `Update` ou no main thread** — congela o jogo (1.8 de novo).
2. **Colocar lógica de WebSocket dentro do `CardProxy`** — carta visual misturada com socket; impossível de testar e de trocar biblioteca.
3. **Achar que “instalei o pacote” = networking pronto** — ainda faltam contrato, auth, loop de receive e aplicação de estado.
4. **Ignorar `WebSocketState`** — enviar com socket `Closed` vira exceção confusa.
5. **Tratar qualquer pacote Unity Netcode como substituto do seu backend** — este curso assume **seu** servidor WebSocket.

---

## 6. Boas práticas

- **Encapsule** a biblioteca atrás de um cliente seu (`GameWebSocketClient` / `IGameSocket`).
- Exponha operações em **`Task`/`async`**, alinhadas à 1.8.
- Separe: **transporte** (esta aula) × **mensagens tipadas** (3.1 + 3.4) × **visual** (Tópico 2).
- Defina cedo se o alvo inclui **WebGL** — isso influencia a biblioteca, não só o build final.
- Use `CancellationToken` quando puder (cancelar connect ao sair da cena) — hábito bom antes da 3.5/3.7.
- Alinhe com o backend a URL (`ws` vs `wss`) e o path (`/ws`, `/match`, etc.).

---

## 7. Resumo da aula

- WebSocket no Unity = **biblioteca + wrapper**, não reinventar o protocolo.
- `ClientWebSocket` é a base .NET (`ConnectAsync` / `SendAsync` / `ReceiveAsync` / `CloseAsync`).
- Receive é um **loop assíncrono**, não um `Update` bloqueante.
- O cliente de rede **não** é o `CardProxy`; é uma camada ao lado da cena.
- WebGL exige outro backend de transporte; a interface do wrapper protege o resto do jogo.
- Próximas aulas: autenticação na conexão, JSON de verdade, eventos open/close, sync.

---

## 8. Exercício

No papel (ou num `.md`), **sem** precisar compilar no Editor:

1. Escreva a interface (só assinaturas) de um `IGameSocket` com: conectar, enviar texto, receber texto, fechar, e uma forma de saber se está conectado.  
2. Em 5–8 linhas, explique **por que** `CardProxy` (aula 2.4) não deve ser a classe que instancia `ClientWebSocket`.  
3. Liste **duas** razões para preferir um wrapper (`GameWebSocketClient`) em vez de chamar `ClientWebSocket` espalhado em vários `MonoBehaviour`s.  
4. Responda em uma frase: o que muda na escolha da biblioteca se o MVP for publicado em **WebGL**?

Use só o conteúdo desta aula (+ o mapa da 3.1 / async da 1.8). Não implemente auth nem parser JSON completo.

---

## 9. Resposta do exercício

### Item 1 — interface `IGameSocket` (exemplo válido)

```csharp
using System.Threading.Tasks;

public interface IGameSocket
{
    bool IsConnected { get; }
    Task ConnectAsync(string url);
    Task SendTextAsync(string text);
    Task<string> ReceiveTextAsync();
    Task CloseAsync();
}
```

Nomes equivalentes (`Connect`, `SendAsync`, propriedade `Connected`) também servem, desde que cubram conectar, enviar, receber, fechar e estado.

### Item 2 — por que não no `CardProxy`

`CardProxy` é a **camada visual** da carta (Transform, Renderer, clique). `ClientWebSocket` é **transporte de rede** da partida. Misturar os dois acopla Prefab/carta ao protocolo, dificulta testar, trocar biblioteca (ex.: WebGL) e impede um único canal compartilhado por toda a mesa.

### Item 3 — duas razões para o wrapper

1. **Trocar transporte sem reescrever o jogo** — desktop com `ClientWebSocket` vs WebGL com JS atrás da mesma `IGameSocket`.  
2. **Um só lugar** para connect/send/receive/estado — evita vários `MonoBehaviour`s abrindo sockets e espalhando buffers/`WebSocketMessageType`.

### Item 4 — WebGL

No WebGL o navegador expõe WebSocket via JavaScript; `ClientWebSocket` nativo .NET não é o caminho — é preciso biblioteca/abstração que use o socket do browser.

**Pontos-chave da solução:**

- Interface fina de transporte (`IGameSocket`)
- Visual (`CardProxy`) ≠ rede
- Wrapper centraliza e permite trocar implementação (inclusive WebGL)

---

## 10. Perguntas e respostas da sessão

### 10.1 Onde o `NetworkBootstrap` fica na Hierarchy?

Não precisa ser um objeto “mágico” do Unity. Em geral você coloca num **GameObject vazio** criado só para isso — por exemplo `Network` ou `GameSystems` — na raiz da cena (ou sob um empty `Systems`), **não** no `CardProxy`, na carta, nem na Main Camera.

Motivo: o script é **infraestrutura da partida** (abrir o canal), não parte visual da mesa. Qualquer `GameObject` ativo na cena serve tecnicamente; o que importa é a **organização**: um lugar óbvio, único, que não some com Prefabs de carta.

Padrão comum (eco da 2.2 com âncoras/empties):

```text
CardTable (ou sua cena)
├── Environment
├── Gameplay
│   └── HandAnchor ...
└── Systems          ← empty
    └── Network      ← empty + NetworkBootstrap
```

`Start`/`Awake` desse objeto rodam como qualquer outro `MonoBehaviour` ativo. Evite duplicar o mesmo bootstrap em vários objetos (várias conexões acidentais).

### 10.2 O que é WebGL?

**WebGL** é uma forma de rodar gráficos 3D (e, no Unity, o **jogo inteiro**) **dentro do navegador**, via JavaScript + API gráfica do browser — sem instalar um `.exe`.

No curso: um dos alvos possíveis de build do MVP (Tópico 10). Por isso a aula citou WebGL: no browser o WebSocket “de verdade” é o do JavaScript; o `ClientWebSocket` do .NET **não** é o caminho nativo ali — daí a ideia de um wrapper/`IGameSocket` que possa trocar o transporte sem reescrever o card game.
