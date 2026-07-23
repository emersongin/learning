---
module_number: 3
lesson_in_module: 1
lesson_number: 3-1
lesson_name: Conceitos de networking e WebSocket
captured_date: 2026-07-23
course: unity
---

# Lição 3.1 — Conceitos de networking e WebSocket

**Tópico 3:** Networking e WebSocket  
**Objetivo:** Entender comunicação cliente-servidor em tempo real  
**Pré-requisito:** Lição 2.8 — Tags, Layers e Find/GetComponent

---

## 1. Introdução

Na aula 2.8 você aprendeu a **achar** objetos na cena (`FindWithTag`, `GetComponent`) e a amarrar a mesa local (`SceneBinder`, âncoras, proxies). Até agora o jogo “mora” só no Unity.

Nesta aula a gente muda o mapa mental: o **estado da verdade** do card game multiplayer não fica na Hierarchy — fica no **servidor**. O cliente Unity **conecta**, **envia intenções** e **recebe eventos**. O canal típico para isso é **WebSocket**.

**Por que importa?** Sem modelo claro de cliente-servidor e de mensagens, você mistura “o que eu cliquei” com “o que o servidor autorizou”, e o multiplayer vira inconsistência (duas mãos diferentes, turno errado, carta fantasma).

**Onde usa?** Em todo o Tópico 3 e no MVP: conectar ao backend, autenticar, enviar jogada, receber atualização de estado — sempre sobre esses conceitos.

---

## 2. Teoria

### 2.1 Cliente, servidor e “quem manda”

| Papel | Responsabilidade no card game |
|--------|-------------------------------|
| **Cliente (Unity)** | Mostra a mesa, captura input, anima, **pede** ações |
| **Servidor (seu backend)** | Valida regras, guarda o estado oficial, avisa os jogadores |

Regra de ouro: **o servidor é a fonte da verdade**. O cliente pode ser otimista na UI (“mostrar a carta saindo da mão”), mas o resultado oficial só vale depois da confirmação do servidor.

### 2.2 HTTP vs WebSocket (intuição)

Você já conhece HTTP (REST): cliente pergunta → servidor responde → conexão “acaba” (na prática, request/response).

| | HTTP (request/response) | WebSocket |
|--|-------------------------|-----------|
| Direção | Cliente inicia quase sempre | **Bidirecional** depois de aberto |
| Modelo | Pedido → resposta | Canal aberto: mensagens nos dois sentidos |
| Bom para | Login, fetch de deck, assets | Turno, jogada, “oponente jogou”, ping |
| Ruim para | Empurrar eventos o tempo todo | Só “buscar um JSON uma vez” |

No card game: login/lista de decks pode ser HTTP; **durante a partida**, WebSocket encaixa melhor porque o servidor precisa **empurrar** eventos (“seu turno”, “carta resolvida”) sem o cliente ficar perguntando a cada frame.

### 2.3 O que é WebSocket, em uma frase

WebSocket é um **canal persistente** entre cliente e servidor: depois do *handshake*, os dois podem enviar mensagens a qualquer momento, tipicamente texto (JSON) ou binário.

Fluxo mental:

1. Cliente abre conexão (`ws://` ou `wss://`)
2. Handshake HTTP “vira” WebSocket
3. Canal fica **aberto**
4. Mensagens vão e vêm até alguém fechar (ou a rede cair)

### 2.4 Mensagens, não “chamadas de método”

No WebSocket você não chama `jogarCarta()` remoto como se fosse função local. Você **envia uma mensagem** e, depois, **recebe outra** (ou várias).

Exemplo de forma (conceitual, JSON):

```text
Cliente → Servidor:  { "type": "PlayCard", "cardId": "c12", "target": "slot3" }
Servidor → Cliente:  { "type": "CardPlayed", "cardId": "c12", "owner": "p1", ... }
Servidor → Oponente: { "type": "CardPlayed", ... }  // mesma verdade, outro cliente
```

Pense em **eventos tipados** (`type` / `event`), não em “string solta sem contrato”.

### 2.5 Latência, ordem e “o jogo não trava”

Rede tem **atraso** e às vezes **perda/queda**. Por isso a aula 1.8 (`async`/`await`) importa: conectar e esperar mensagem **não pode** travar o `Update` da Unity.

Enquanto a mensagem não chega:

- a tela continua rodando (animação, UI)
- o cliente espera o evento **assincronamente**
- quando chega, o script aplica o estado (ou enfileira para o frame certo — detalhes nas próximas aulas)

### 2.6 Modelo mental do MVP (Unity + seu backend)

```text
[Input Unity] → intenção local → mensagem WebSocket → [Servidor valida]
                                                      ↓
[Renderer / UI / Prefabs] ← eventos / estado ←────────┘
```

Tags, Prefabs e `GetComponent` (Tópico 2) continuam sendo a **camada visual**. Networking é a **camada de verdade remota**. As duas se encontram depois: “recebi `CardPlayed` → achar o proxy / spawnar Prefab / animar”.

Nesta aula **não** entramos em biblioteca C#, auth tokens nem reconexão — só o mapa conceitual.

---

## 3. Exemplos simples

### Exemplo A — conversa de uma jogada (só o protocolo mental)

```text
1. Jogador clica na carta (Input — aula 2.7)
2. Cliente NÃO remove a carta da mão como verdade final
3. Cliente envia: PlayCard { cardId }
4. Servidor: regra ok? mana? turno?
5a. OK  → broadcast CardPlayed para os clientes
5b. NOK → envia ActionRejected { reason } só para quem pediu
6. Cliente aplica visual com base no evento do servidor
```

### Exemplo B — por que “perguntar HTTP a cada segundo” é frágil

```text
Loop ruim:
  a cada 1s → GET /match/state
  → atraso artificial, spam, e ainda assim atrasa eventos do oponente

Canal WebSocket:
  servidor envia StateChanged / CardPlayed quando acontece
  → cliente reage na hora (sujeito à latência da rede, não a um timer arbitrário)
```

### Exemplo C — mensagem mínima com tipo

```csharp
// Ilustração educacional — contrato de mensagem, não cliente Unity completo
public class NetMessage
{
    public string Type;   // "PlayCard", "CardPlayed", "YourTurn"...
    public string Payload; // JSON interno ou campos depois
}
```

O ponto: **sempre** haver um discriminador (`Type`) para o cliente saber o que fazer.

---

## 4. Casos extremos

- **Mensagem chega fora de ordem** (raro em um único TCP/WebSocket bem usado, mas o *seu* app pode processar mal se misturar filas). Trate estado por **versão** ou sequência quando o backend oferecer.
- **Dois cliques rápidos** antes da resposta: o servidor pode rejeitar a segunda; o cliente não deve assumir que “clicou = jogou”.
- **Desconexão no meio do turno**: o canal morre; o estado oficial continua no servidor (reconexão é aula futura).
- **Cliente “hackeia” a mão local**: irrelevante se o servidor valida — por isso a verdade não fica só no `CardProxy`.
- **Firewall / proxy**: `ws://` sem TLS pode falhar em produção; `wss://` é o caminho real (só conceito por enquanto).

### 4.1 Como resolver cliques duplos antes da resposta

**No cliente (Unity)**  
Enquanto a intenção ainda não foi confirmada (ou rejeitada), trate a jogada como **em voo**:
- ignore novos cliques na mesma ação (ou na mesma carta);
- ou desabilite o input da mão até chegar `CardPlayed` / `ActionRejected`.

Assim o segundo clique **nem vira mensagem** — ou vira no máximo uma que você já sabe que deve ignorar.

**No servidor (sempre)**  
Mesmo que o segundo clique escape, o backend **valida**: turno, carta ainda na mão, etc. A segunda `PlayCard` inválida vira `ActionRejected`. O cliente **não** remove a carta só porque clicou; só aplica visual com o evento oficial.

Resumo: **trava de UI/intenção no cliente** + **validação no servidor**. O cliente evita spam; o servidor continua sendo a verdade se algo passar.

---

## 5. Erros comuns

1. **Tratar o cliente como autoridade** — “já tirei a carta da mão no Unity, o servidor que se vire”.  
2. **Confundir HTTP com WebSocket** — achar que WebSocket é “REST mais rápido” em vez de canal de eventos.  
3. **Mensagens sem tipo** — um JSON genérico sem `type` vira `if` impossível de manter.  
4. **Bloquear a main thread** esperando rede (eco da 1.8) — jogo congela.  
5. **Misturar “intenção” com “estado confirmado”** no mesmo fluxo visual sem feedback de rejeição.

---

## 6. Boas práticas

- Desenhe o **contrato de eventos** (lista de `type`s) antes de codificar o cliente.
- Separe mentalmente: **Input → intenção → rede → estado → visual**.
- Prefira mensagens **pequenas e explícitas** a um “mega estado” a cada clique (a sincronização fina vem nas aulas 3.4–3.6).
- Assuma **falha e latência** desde o desenho (mesmo sem implementar reconexão ainda).
- Alinhe com o time de backend: nomes de eventos, campos, códigos de erro.

---

## 7. Resumo da aula

- No multiplayer, o **servidor** é a fonte da verdade; o Unity é cliente visual + intenções.
- **WebSocket** = canal **persistente e bidirecional**, ideal para eventos de partida.
- Comunicação = **mensagens tipadas**, não chamadas de método mágicas.
- Rede é **assíncrona**; não trave o jogo esperando resposta.
- Próximas aulas: biblioteca, conexão, JSON, eventos de conexão e sincronização.

---

## 8. Exercício

Sem abrir ainda a biblioteca WebSocket do Unity, faça no papel (ou em um `.md` seu):

1. Liste **6 tipos de mensagem** que seu card game MVP precisaria no canal (pelo menos 2 do cliente→servidor e 2 do servidor→cliente).  
2. Para cada tipo, escreva em uma linha: **quem envia**, **quando**, e **o que o outro lado faz ao receber**.  
3. Escreva um parágrafo curto respondendo: *“Por que o clique na carta (aula 2.7) não deve apagar a carta da mão sozinho, sem evento do servidor?”*

Use só o que vimos nesta aula (e o contexto do Tópico 2 / async da 1.8). Não precisa de código compilando.

---

## 9. Resposta do exercício

### Item 1 e 2 — seis tipos de mensagem (exemplo válido)

| Tipo | Direção | Quando | Ao receber |
|------|---------|--------|------------|
| `PlayCard` | Cliente → Servidor | Jogador confirma jogar uma carta | Servidor valida regras (turno, mana, carta na mão) |
| `EndTurn` | Cliente → Servidor | Jogador encerra o turno | Servidor avança o fluxo de turno se for legal |
| `CardPlayed` | Servidor → Clientes | Jogada aceita | Clientes atualizam mesa/mão (proxy visual) |
| `ActionRejected` | Servidor → Cliente que pediu | Jogada inválida | Cliente cancela feedback otimista / mostra erro |
| `YourTurn` | Servidor → Cliente | Vez daquele jogador | Cliente libera input de intenções da mão |
| `MatchState` | Servidor → Cliente | Entrada na partida ou resync | Cliente reconstrói a mesa a partir do estado oficial |

Outros nomes equivalentes (`DrawCard`, `OpponentPlay`, `TurnChanged`) também servem, desde que haja tipos claros e papéis definidos.

### Item 3 — por que o clique sozinho não apaga a carta

O clique (aula 2.7) é só **intenção local**. No multiplayer, a **fonte da verdade** é o servidor: ele valida turno, regras e posse da carta. Se o Unity remover a carta da mão antes de um evento como `CardPlayed` (ou após `ActionRejected`), a mesa local pode divergir do estado oficial — carta fantasma, mão dessincronizada ou “jogada” que o backend nunca aceitou. O fluxo certo é: input → mensagem → confirmação/rejeição → então o visual.

**Pontos-chave da solução:**

- Contrato com `type`s explícitos (cliente→servidor e servidor→cliente)
- Cada mensagem tem remetente, momento e efeito
- Clique ≠ estado confirmado; servidor autoriza a mudança visual da mão
