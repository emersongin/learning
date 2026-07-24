---
module_number: 3
lesson_in_module: 3
lesson_number: 3-3
lesson_name: Conexão e autenticação com API
captured_date: 2026-07-24
course: unity
---

# Lição 3.3 — Conexão e autenticação com API

**Tópico 3:** Networking e WebSocket  
**Objetivo:** Estabelecer conexão autenticada com o backend  
**Pré-requisito:** Lição 3.2 — Biblioteca WebSocket em C#

---

## 1. Introdução

Na 3.2 você montou o **transporte**: `IGameSocket` / `GameWebSocketClient`, `ConnectAsync` / `Send` / `Receive`, e o encaixe no `NetworkBootstrap` (sob `Systems` / `Network`). Ainda faltava uma pergunta prática: **quem pode entrar nesse canal?**

Nesta aula você vai aprender:

- O fluxo típico: **login HTTP → token → WebSocket**
- Como passar autenticação na **abertura** do canal (query, header ou primeira mensagem)
- O que o cliente Unity precisa saber **antes** de mandar `PlayCard`
- O que fazer quando a conexão ou o token falham

**Por que importa?** Sem auth, qualquer um abre `ws://` e finge ser outro jogador. No card game multiplayer, identidade e partida vêm do servidor — o socket só é útil **depois** de o backend saber quem você é.

**Onde usa?** Em todo o resto do Tópico 3 e no MVP: entrar na mesa, reconectar (ideia na 3.7) e enviar intenções com identidade válida.

---

## 2. Teoria

### 2.1 Duas portas, dois papéis

Você já conhece isso do backend (Go/TS). No cliente Unity a mesma divisão ajuda:

| Canal | Uso típico no MVP |
|--------|-------------------|
| **HTTP** | Login, refresh de token, listar decks, criar/entrar em partida |
| **WebSocket** | Durante a partida: intenções e eventos em tempo real |

Regra mental: **credenciais e sessão** costumam nascer no HTTP; o WebSocket **prova** essa sessão e mantém o canal da partida.

### 2.2 O que “autenticar o WebSocket” significa

Não é “mandar senha a cada `PlayCard`”. É:

1. Obter uma **prova de identidade** (ex.: JWT / session token)
2. Abrir o WebSocket **apresentando** essa prova
3. O servidor aceita → canal fica ligado a um **jogador** (e, em geral, a uma **partida**)
4. Só então o loop de receive da 3.2 começa a fazer sentido para o jogo

Se o servidor rejeitar o token, o socket **não** deve ser tratado como “conectado para jogar” — mesmo que a TCP/WS tenha aberto por um instante.

### 2.3 Três padrões comuns de passar o token

Alinhe **um** com o seu backend (não invente os três no mesmo cliente):

| Padrão | Ideia | Prós / atenção |
|--------|--------|----------------|
| **A) Query string** | `wss://host/ws?token=...` | Simples; token pode ir para logs/proxies — preferir `wss` |
| **B) Header no handshake** | `Authorization: Bearer ...` via `ClientWebSocket.Options` | Limpo em desktop; em **WebGL** headers custom no upgrade nem sempre são viáveis |
| **C) Primeira mensagem** | Conecta → envia `{ "type": "Auth", "token": "..." }` → espera `AuthOk` / `AuthFail` | Flexível; o canal só vira “jogo” depois do `AuthOk` |

Para o curso: o importante é o **contrato** com o backend, não memorizar um único padrão “certo”.

### 2.4 Fluxo ponta a ponta (cliente)

```text
1. Jogador informa usuário/senha (ou já tem refresh token)
2. HTTP POST /login  →  { accessToken, ... }
3. (opcional) HTTP para match/lobby → matchId
4. ConnectAsync(url + auth, conforme o contrato)
5. Se padrão C: Send Auth → await AuthOk
6. Só agora: IsAuthenticated = true → iniciar receive loop “de jogo”
```

Eco da 3.1: conectar ≠ estar pronto para crer em estado. Aqui: **socket aberto ≠ autenticado**.

### 2.5 O que o wrapper ganha nesta aula

Na 3.2, `ConnectAsync(string url)` bastava. Agora o cliente de jogo precisa de algo como:

- `ConnectAsync(url)` **ou** `ConnectAuthenticatedAsync(url, token)`
- Distinção clara: `IsConnected` (transporte) vs `IsAuthenticated` (sessão aceita)
- Falha de auth → fechar / não iniciar o loop de partida

Ainda **não** é a aula de JSON fino de `PlayCard` (3.4) nem de reconnect (3.7). É: **entrar no canal com identidade**.

### 2.6 O que esta aula **não** resolve (de propósito)

| Assunto | Aula |
|---------|------|
| Serializar/desserializar todas as mensagens tipadas | 3.4 |
| `OnOpen` / `OnClose` / eventos de ciclo | 3.5 |
| Reconexão automática com o mesmo token | 3.7 |
| Aplicar estado na mesa | 3.6+ |

---

## 3. Exemplos simples

### Exemplo A — login HTTP (ilustração educacional)

```csharp
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;

// Exemplo educacional — não é cliente de produção
public class AuthApi
{
    private readonly HttpClient _http = new HttpClient();

    public async Task<string> LoginAsync(string baseUrl, string user, string pass)
    {
        // Corpo simplificado; no projeto real use o JSON que o backend espera
        string body = $"{{\"username\":\"{user}\",\"password\":\"{pass}\"}}";
        var content = new StringContent(body, Encoding.UTF8, "application/json");

        HttpResponseMessage response =
            await _http.PostAsync(baseUrl + "/login", content);

        response.EnsureSuccessStatusCode();
        string json = await response.Content.ReadAsStringAsync();

        // Didático: imagine que o backend devolve { "accessToken": "..." }
        // Na 3.4 você parseia de verdade; aqui o ponto é "obter o token"
        return ExtractTokenSomehow(json);
    }

    private string ExtractTokenSomehow(string json) => json; // placeholder didático
}
```

Ideia: **primeiro** a prova de identidade; **depois** o WebSocket.

### Exemplo B — conectar com token na URL (padrão A)

```csharp
public async Task ConnectWithTokenAsync(IGameSocket socket, string wsBase, string token)
{
    string url = wsBase + "?token=" + Uri.EscapeDataString(token);
    await socket.ConnectAsync(url);
    // Se o servidor valida no handshake, ConnectAsync só completa se aceitou
}
```

### Exemplo C — auth na primeira mensagem (padrão C)

```csharp
public async Task AuthenticateAfterConnectAsync(
    IGameSocket socket, string token)
{
    await socket.ConnectAsync("wss://api.exemplo.com/ws");

    // Mensagem mínima de auth — formato alinhado ao backend
    await socket.SendTextAsync(
        "{\"type\":\"Auth\",\"token\":\"" + token + "\"}");

    string reply = await socket.ReceiveTextAsync();
    // Didático: se reply não for AuthOk → CloseAsync e tratar como falha
}
```

### Exemplo D — encaixe no bootstrap (só o fluxo)

```csharp
// Ilustração: ordem das etapas, não um NetworkBootstrap completo
public class NetworkBootstrap : MonoBehaviour
{
    async void Start()
    {
        // 1) token (HTTP) — ex.: AuthApi.LoginAsync(...)
        // 2) ConnectAuthenticated / Auth na primeira mensagem
        // 3) só então: loop de receive de jogo (aulas seguintes)
    }
}
```

Ordem importa: **não** começar a interpretar `CardPlayed` antes de `AuthOk` (no padrão C).

---

## 4. Casos extremos

- **Token expirado no meio da partida:** o socket pode fechar com código/razão de auth, ou o servidor manda `AuthFail` / `SessionExpired`. Reconexão com refresh é tema da 3.7 — aqui, saiba que o token **não é eterno**.
- **Connect “abre” e logo fecha:** em vários backends, handshake WS aceita e a rejeição de auth vem logo em seguida. Trate como **falha de sessão**, não como “bug de Prefab”.
- **WebGL + header `Authorization`:** pode não funcionar como no desktop. Se o MVP for browser, combine cedo com o backend (query ou primeira mensagem costumam ser mais portáveis).
- **Token na query em logs:** proxies e access logs podem gravar a URL. Prefira `wss://` e combine TTL curto / refresh com o time de backend.
- **Dois logins, um socket:** novo login não “conserta” sozinho um socket antigo com token velho — feche o canal anterior (eco da 3.2: nova instância após close).

---

## 5. Erros comuns

1. **Abrir WebSocket sem token e “ver o que acontece”** — no multiplayer real, o servidor deve recusar; no cliente, não avance para o loop de jogo.
2. **Guardar senha no `MonoBehaviour` / Prefab** — senha só no fluxo de login; no jogo, só o **token** (e com cuidado).
3. **Misturar `IsConnected` com “posso jogar”** — transporte aberto ≠ autenticado ≠ estado da mesa sincronizado.
4. **Hardcodar token de teste no script de produção mental** — ok para sandbox local; separe config (URL, ambiente) da lógica.
5. **Chamar API Unity (UI, Instantiate) dentro do callback de falha de auth sem cuidado** — mesma disciplina da 3.2: rede assíncrona; UI na main thread quando for o caso.
6. **Assumir o padrão de auth do tutorial genérico** — o contrato é o **seu** backend; query vs header vs primeira mensagem é decisão de time.

---

## 6. Boas práticas

- **Separe** `AuthApi` (HTTP) de `IGameSocket` (transporte) — responsabilidades claras.
- Defina no cliente dois estados: conectado e **autenticado**.
- Alinhe com o backend: URL (`ws`/`wss`), path, nome do campo do token, mensagem `Auth` / `AuthOk`.
- Use `wss://` fora de localhost.
- Em falha de auth: feche o socket, informe a UI (“sessão inválida”), **não** finja partida.
- Guarde o token em memória de sessão do cliente; refresh/expiry entram depois na resiliência.
- Mantenha o wrapper trocável (WebGL) — a forma de passar token pode mudar; a ideia “provar identidade antes do jogo” não.

---

## 7. Resumo da aula

- Login/sessão costuma nascer no **HTTP**; o WebSocket **apresenta** a prova e mantém a partida.
- Socket aberto ≠ autenticado.
- Três padrões: query, header no handshake, primeira mensagem — um contrato com o backend.
- O bootstrap ordena: token → connect/auth → só então receive de jogo.
- WebGL e logs influenciam **como** o token viaja; não se o auth é necessário.
- Próximas aulas: JSON das mensagens tipadas, eventos open/close, sync e reconexão.

---

## 8. Exercício

No papel (ou num `.md`), **sem** precisar compilar no Editor:

1. Desenhe em 5–8 linhas o fluxo do cliente do **login até “pronto para receber eventos de partida”**, citando HTTP e WebSocket.  
2. Escolha **um** dos padrões A/B/C e escreva: (a) a URL ou a mensagem de auth (formato inventado mas claro) e (b) **uma** vantagem e **um** risco desse padrão.  
3. Explique em 2–4 frases a diferença entre `IsConnected` e `IsAuthenticated` no cliente do card game.  
4. Responda: se o MVP for **WebGL**, qual padrão (A, B ou C) você **evitaria** como primeira opção, e por quê?  

Use só o conteúdo desta aula (+ transporte da 3.2 e mapa da 3.1). Não implemente parser JSON completo nem reconexão automática.

---

## 9. Resposta do exercício

### Item 1 — fluxo login → pronto para partida

1. Jogador envia usuário/senha (ou usa refresh) via **HTTP POST /login**.  
2. Backend devolve `accessToken` (e opcionalmente dados de sessão).  
3. (Opcional) HTTP para lobby/match → obtém `matchId` / URL do canal.  
4. Cliente abre **WebSocket** apresentando o token (query, header ou primeira mensagem — conforme contrato).  
5. Servidor aceita a identidade (`handshake` ok ou `AuthOk`).  
6. Cliente marca sessão autenticada.  
7. Só então inicia o loop de receive “de jogo” e considera-se pronto para eventos de partida.

### Item 2 — um padrão (exemplo: C — primeira mensagem)

**(a)** Após `ConnectAsync("wss://api.exemplo.com/ws")`, envia:

```text
{ "type": "Auth", "token": "<accessToken>" }
```

e espera algo como `{ "type": "AuthOk" }` (ou `AuthFail`).

**(b)** Vantagem: funciona bem quando headers custom no upgrade são limitados; o jogo só “liga” depois do `AuthOk`.  
Risco: há uma janela com socket aberto mas ainda sem sessão — o cliente **não** deve tratar mensagens de partida antes do ok.

*(Respostas com A ou B também valem se vantagem/risco forem coerentes: A simples mas token em logs/URL; B limpo no desktop mas frágil no WebGL.)*

### Item 3 — `IsConnected` vs `IsAuthenticated`

`IsConnected` = o **transporte** WebSocket está aberto (canal existe).  
`IsAuthenticated` = o **servidor aceitou** a identidade/sessão neste canal.  
Dá para estar conectado e ainda não autenticado (padrão C), ou ter perdido a sessão (token inválido) mesmo após um open breve. “Posso jogar” exige autenticado — não só conectado.

### Item 4 — WebGL: evitar como primeira opção

Evitar o **padrão B (header no handshake)** como primeira opção: no WebGL o upgrade WebSocket passa pelo browser/JS e headers custom como `Authorization` nem sempre estão disponíveis como no `ClientWebSocket` desktop. Preferir A (query) ou C (primeira mensagem), alinhado com o backend.

**Pontos-chave da solução:**

- HTTP para obter token; WebSocket para provar sessão e jogar
- Conectado ≠ autenticado
- Um padrão de auth alinhado ao backend (e portável se o alvo for WebGL)
