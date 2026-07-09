---
module_number: 4
lesson_in_module: 9
lesson_number: 4-9
lesson_name: Polimorfismo
captured_date: 2026-07-09
course: modelagem-de-dominio-ddd
---

# Módulo 4 — Análise Orientada a Objetos (OOA)
## Aula 9: Polimorfismo

**Progresso:** 33/129 aulas · Módulo 4 (8/12 concluídas)  
**Objetivo:** substituir condicionais por designs polimórficos.

---

## 1. Introdução

Nesta aula, você aprendeu **polimorfismo** como técnica de modelagem/análise OO para **substituir condicionais** (if/switch) por **variação encapsulada em tipos**, deixando o domínio mais legível e extensível.

Isso importa porque condicionais tendem a virar “pontos de crescimento” onde bugs e regras novas se acumulam. Você usa isso ao modelar **regras que mudam por tipo/estado/canal** (ex.: formas de pagamento, modalidades de entrega, políticas de preço, etapas de um fluxo).

---

## 2. Teoria

**Polimorfismo** (no sentido prático de OOA/DDD) é: *“escolher comportamento pelo tipo do objeto, não por um if que inspeciona dados do objeto”*.

Em vez de um bloco central que pergunta “qual caso é esse?”, você coloca o comportamento onde ele pertence e deixa o runtime escolher.

### O padrão mental

- **Com condicional:** um “coordenador” decide o que fazer para cada caso.
- **Com polimorfismo:** cada “caso” vira um **objeto com o mesmo contrato**, e a decisão fica implícita na escolha do tipo.

### Onde isso aparece em modelagem de domínio

- **Variação por tipo:** “Pagamento por Cartão vs Boleto”, “Entrega Expressa vs Normal”.
- **Variação por regra/política:** desconto que depende do perfil do cliente.
- **Variação por estado:** um pedido “Rascunho” aceita operações que um pedido “Pago” não aceita.

### O objetivo (o que você ganha)

- **Extensibilidade:** adicionar um novo caso sem editar um switch central.
- **Localidade:** regras ficam perto do conceito que as representa.
- **Teste:** cada caso vira uma unidade testável isolada.
- **Linguagem ubíqua:** “Cartão”, “Boleto”, “Expressa” viram nomes concretos no modelo (quando fazem sentido no domínio).

---

## 3. Exemplos simples

### Exemplo 1 — Variação por tipo de cobrança (conceitual)

Você tem “tipo de cobrança” que calcula uma taxa de forma diferente. Em vez de:

- “se for cartão, taxa A”
- “se for boleto, taxa B”
- “se for pix, taxa C”

Você modela “Cartão”, “Boleto”, “Pix” como variações do mesmo contrato: **calcular taxa**.

### Exemplo 2 — Variação por política de desconto

Em vez de `if cliente.vip ... else if cupom ...`, você modela políticas como objetos (ex.: `DescontoVip`, `DescontoCupom`, `SemDesconto`) que respondem ao mesmo contrato “calcular desconto”.

A decisão de **qual política aplicar** ainda existe, mas fica:

- **na borda** (ex.: escolha baseada em entrada do caso de uso), ou
- em um **catálogo/estratégia** explícita do domínio,

e não num switch que mistura regra e orquestração.

---

## 4. Casos de borda

- **Explosão de classes/tipos:** se você criar um tipo para cada micro-variação, o modelo fica burocrático. Use quando a variação é **estável e nomeável** no domínio.
- **Variação combinatória:** quando existem muitas dimensões (tipo × país × canal), combine com **composição** (políticas plugáveis), em vez de subclasses para tudo.
- **Regra muda com frequência:** talvez seja melhor modelar como **Policy/Specification** do que como hierarquia de tipos.
- **Tipo definido por dados:** a seleção do tipo vira um passo explícito (ex.: factory/mapper), mas o comportamento interno segue polimórfico.

---

## 5. Erros comuns

- **Trocar `switch` por `switch` espalhado:** criar várias classes, mas manter um if central para decidir tudo.
- **Polimorfismo onde não há conceito:** inventar tipos que não fazem sentido para o negócio (perde linguagem ubíqua).
- **Herança por padrão:** usar herança quando composição resolveria melhor.
- **Enfiar regra no “controller”:** o controller/caso de uso vira o “if gigante” e o domínio fica anêmico.

---

## 6. Boas práticas

- **Nomeie pela linguagem do domínio:** se “Boleto” é um termo real, ótimo; se não é, desconfie.
- **Prefira contratos claros:** “o que varia?” → crie um contrato pequeno (ex.: “calcular taxa”, “validar”, “autorizar”).
- **Decisão na borda, comportamento no centro:** escolha a variação no caso de uso/factory, mas deixe a regra viver no objeto polimórfico.
- **Use composição quando houver múltiplas dimensões:** uma entidade pode *ter* uma política, em vez de *ser* uma subclasse.

---

## 7. Resumo da aula

- Polimorfismo ajuda a **eliminar condicionais** modelando variações como **tipos** sob um **mesmo contrato**.
- Funciona bem quando a variação é **nomeável**, **coesa** e **testável** como conceito do domínio.
- Cuidado com **over-modeling** e variações combinatórias; muitas vezes **composição** é melhor que herança.

---

## 8. Exercício

Escolha um domínio simples (ex.: “pedido e pagamento”, “assinatura”, “frete”, “matrícula em curso”) e faça:

1) Escreva **3 regras** que normalmente virariam um `if/switch`.  
2) Para cada regra, identifique:
   - o **contrato comum**
   - as **variações** (3 casos)
3) Descreva como você modelaria isso com polimorfismo:
   - nomes dos tipos/estratégias
   - onde fica a decisão de qual tipo usar (borda/factory/caso de uso)
   - o que você deixaria fora do polimorfismo (se houver)

---

## Resposta do exercício (modelo)

### Domínio escolhido: checkout de e-commerce (cálculo de frete)

#### (1) Três regras que virariam `if/switch`

1) **Regra A (prazo):** entrega expressa tem prazo menor, mas só vale para certas regiões.  
2) **Regra B (custo):** entrega normal é mais barata e pode ser grátis acima de um valor mínimo.  
3) **Regra C (restrição):** itens perigosos não podem ir por expressa.

#### (2) Contrato comum

> “Um método de entrega precisa conseguir **cotação de entrega** (prazo + custo + motivo de indisponibilidade, se houver).”

#### (3) Variações (tipos)

- `EntregaExpressa`
- `EntregaNormal`
- `RetiradaNaLoja` (exemplo de terceiro caso comum)

#### (4) Onde fica a decisão de qual tipo usar

- Na **borda** (caso de uso/serviço de aplicação) ou numa **factory** baseada na entrada (o cliente seleciona “expressa”, “normal”, “retirada”).

#### (5) O que manter fora do polimorfismo

- O “catálogo” de métodos disponíveis por região/loja pode ser uma consulta/configuração (um **serviço** ou **catálogo**) que apenas informa quais opções existem; a regra de cálculo/validação de cada opção fica dentro do tipo correspondente.

