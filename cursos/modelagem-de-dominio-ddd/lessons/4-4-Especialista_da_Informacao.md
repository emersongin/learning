---
module_number: 4
lesson_in_module: 4
lesson_number: 4-4
lesson_name: Especialista da Informação (Information Expert)
captured_date: 2026-07-08
course: modelagem-de-dominio-ddd
---

## Introdução

Nesta aula você aprende a heurística **Especialista da Informação (Information Expert)**: como decidir **quem** deve “saber fazer” algo no modelo. Isso importa porque evita classes “faz-tudo”, reduz acoplamento acidental e aumenta a chance de o comportamento ficar no lugar mais próximo dos dados e regras. Você vai usar isso sempre que estiver modelando responsabilidades (especialmente em entidades, VOs e agregados).

## Teoria

A heurística diz:

- **Atribua uma responsabilidade à classe/objeto que tem a informação necessária para cumpri-la.**
- “Ter a informação” pode significar:
  - **Possuir** os dados (estado).
  - **Ter acesso direto** aos colaboradores que possuem os dados.
  - **Ser o ponto natural** onde a regra é mantida coesa (porque a regra fala “sobre” aquele conceito).

O objetivo não é “colocar tudo perto dos dados” de forma cega. É usar isso como **primeira escolha** para manter o modelo:

- **Coeso** (cada objeto com responsabilidades relacionadas),
- **Expressivo** (as regras ficam onde o vocabulário do domínio faz mais sentido),
- **Com menos dependências** (menos objetos precisando “espiar” outros).

Um jeito prático de aplicar:

1. Pegue uma responsabilidade (ex.: “calcular total do pedido”).
2. Liste quais informações ela precisa (itens, preços, descontos, impostos).
3. Veja quem já possui a maior parte dessas informações **no domínio**.
4. Tente colocar a responsabilidade lá — e só então avalie exceções (serviço de domínio, política, etc.).

## Exemplos simples

### Exemplo 1: Total de um pedido

- Conceitos: **Pedido** e **ItemDoPedido**.
- Responsabilidade: “calcular total do pedido”.
- Informações necessárias: lista de itens e subtotal de cada item.

Pelo Especialista da Informação:

- **Pedido** deve calcular o total porque **ele contém os itens**.
- **ItemDoPedido** pode calcular seu subtotal porque **ele conhece quantidade e preço**.

### Exemplo 2: Validar transição de estado

- Conceito: **Reserva** com estados (ex.: “Criada”, “Confirmada”, “Cancelada”).
- Responsabilidade: “pode confirmar?”
- Informações: estado atual e regras do ciclo de vida.

Especialista da Informação:

- A própria **Reserva** costuma ser a melhor candidata para dizer se pode transitar, porque **a regra é sobre ela** (seu estado e invariantes).

### Exemplo 3: Desconto “global” por campanha

- Conceitos: **Pedido**, **Campanha**, **Cupom**.
- Responsabilidade: “calcular desconto aplicável”.
- Informações: regras da campanha (vigência, elegibilidade) + dados do pedido.

Aqui, o “especialista” pode ser:

- **Campanha/Cupom**, se as regras e parâmetros estão ali (eles “sabem” como aplicar),
- e o **Pedido** só orquestra “aplicar desconto” sem conhecer os detalhes das regras.

(Esse exemplo mostra que “especialista” nem sempre é o objeto com mais dados brutos; às vezes é o objeto que **encapsula a regra**.)

## Casos de borda

- **Informação espalhada**: se a responsabilidade precisa de dados de muitos lugares, colocar em um único objeto pode criar acoplamento. Nesses casos, considere:
  - **Políticas/Specifications** (quando é regra reutilizável),
  - **Serviço de domínio** (quando a operação naturalmente cruza múltiplos conceitos e não “pertence” a um só).
- **Dependência de infraestrutura** (ex.: consultar taxa de câmbio em API): isso não é “informação do domínio” dentro de uma entidade. O domínio pode expressar a necessidade (ex.: “converter moeda”), mas o acesso externo deve ficar fora do núcleo.
- **Dados disponíveis ≠ responsabilidade correta**: às vezes um objeto “tem” o dado, mas a regra é semanticamente de outro conceito (ex.: “limite de crédito” pode ser de **Conta/Cliente**, não do **Pedido**).

## Erros comuns

- **“Manager class” / “God object”**: criar uma classe que conhece tudo e faz tudo “porque é mais fácil”.
- **Anemia por medo de colocar lógica no domínio**: empurrar regras para fora (serviços genéricos) sem necessidade.
- **Fazer o objeto A mexer no estado do objeto B** sem passar por uma responsabilidade do próprio B (quebra encapsulamento e invariantes).
- **Confundir orquestração com regra**: orquestrar um caso de uso (sequência) é diferente de conter uma regra do domínio.

## Boas práticas

- **Comece pelo Especialista da Informação** como padrão e só desvie com um motivo claro (reuso de regra, cross-cutting, integração, etc.).
- **Mantenha invariantes perto do objeto que elas protegem**.
- **Prefira mensagens/intenções** (“pedido.aplicarDesconto(cupom)”) a “pegar dados e calcular fora”.
- **Reavalie após refino**: conforme o modelo evolui, o “especialista” pode mudar (ex.: introduzir VO “Dinheiro”, “Imposto”, “Desconto” muda o encaixe das responsabilidades).

## Resumo da aula

- **Especialista da Informação** ajuda a decidir **onde colocar uma responsabilidade**.
- Coloque a responsabilidade no objeto que **tem os dados** ou **encapsula a regra** necessária.
- Use como heurística inicial para melhorar **coesão**, reduzir **acoplamento** e proteger **invariantes**.
- Quando a responsabilidade cruza muitos conceitos, considere **políticas/specifications** ou **serviços de domínio**.

## Exercício

Escolha um domínio simples (ex.: e-commerce, reservas, biblioteca). Liste 5 responsabilidades e, para cada uma, diga **qual seria o Especialista da Informação** e **quais informações** justificam a escolha.

Sugestão de responsabilidades (adapte ao domínio escolhido):

- “calcular total”
- “validar transição de estado”
- “verificar elegibilidade de desconto”
- “verificar disponibilidade”
- “aplicar regra de cancelamento”

## Resposta-modelo do exercício

Domínio escolhido: **e-commerce** (Pedido, ItemDoPedido, Cupom, Estoque, PolíticaDeCancelamento).

1) Responsabilidade: **“calcular total do pedido”**  
   - Especialista da Informação: **Pedido**  
   - Por quê: o Pedido tem a **coleção de itens** e consegue somar subtotais sem precisar que outro objeto “espie” seus dados.

2) Responsabilidade: **“calcular subtotal de um item”**  
   - Especialista da Informação: **ItemDoPedido**  
   - Por quê: o ItemDoPedido tem **quantidade**, **preço unitário** (ou referência ao produto/preço acordado) e regras do próprio item (ex.: arredondamento local).

3) Responsabilidade: **“verificar elegibilidade de desconto de cupom”**  
   - Especialista da Informação: **Cupom** (ou “RegraDeCupom”/“Campanha”, se existir)  
   - Por quê: a regra é sobre o cupom (vigência, limite de uso, categorias elegíveis, valor mínimo). O Pedido fornece dados (total, itens), mas o Cupom encapsula a lógica de elegibilidade.

4) Responsabilidade: **“reservar/baixar estoque para os itens do pedido”**  
   - Especialista da Informação: **Estoque** (ou “Inventário”)  
   - Por quê: o Estoque é o especialista no **saldo disponível**, **reservas** e **regras de concorrência**; o Pedido não deveria “inventar” como garantir disponibilidade.

5) Responsabilidade: **“decidir se o pedido pode ser cancelado agora”**  
   - Especialista da Informação: **Pedido** (com apoio de uma **PolíticaDeCancelamento**, se as regras variarem por canal/campanha)  
   - Por quê: a decisão depende do **estado atual do pedido** (pago? enviado? entregue?) e dos eventos/status que o Pedido conhece. Se a regra variar, uma Política concentra variabilidade sem virar um “God service”.

