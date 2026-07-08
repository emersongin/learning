---
module_number: 4
lesson_in_module: 5
lesson_number: 4-5
lesson_name: Baixo Acoplamento
captured_date: 2026-07-08
course: modelagem-de-dominio-ddd
---

## Aula: Baixo Acoplamento

### 1) Introdução
Nesta aula você aprende o que é **acoplamento** em design orientado a objetos, como **identificar fontes de acoplamento** e como **reduzi-lo sem destruir a coesão**.

Isso importa porque acoplamento alto torna mudanças caras: uma alteração “pequena” passa a quebrar ou exigir edição em vários lugares. Você vai usar isso ao modelar domínio e ao desenhar casos de uso, serviços e agregados, para manter o modelo **evolutivo**.

### 2) Teoria
**Acoplamento** é o grau de dependência entre partes do sistema (classes, módulos, componentes). Quanto mais uma parte precisa “saber demais” sobre outra para funcionar, maior o acoplamento.

Um jeito prático de pensar:
- **Baixo acoplamento**: eu consigo mudar uma parte com pouco impacto nas outras.
- **Alto acoplamento**: mudanças se propagam, exigem conhecimento detalhado de várias partes, e aumentam risco de regressão.

Fontes comuns de acoplamento alto:
- **Conhecimento de detalhes internos**: uma classe acessa estrutura interna de outra (campos, formatos, regras) em vez de pedir uma operação.
- **Dependências em cascata**: A depende de B, que depende de C… e qualquer mudança em C respinga em A.
- **Dependência de “tipo concreto”**: chamar diretamente uma implementação específica (em vez de depender de um papel/contrato).
- **“Coordenação espalhada”**: várias classes precisam se sincronizar para cumprir uma regra (ninguém “dono” da regra).
- **Representações vazando**: o formato de dados (ex.: como algo é armazenado/serializado) vira parte do contrato.

Heurística central: **toda dependência tem um custo**. O objetivo não é “zero dependências”, e sim **dependências estáveis, pequenas e bem definidas**.

### 3) Exemplos simples
#### Exemplo 1 — Acoplamento por conhecer demais
- Cenário: para calcular se um pedido pode ser enviado, uma classe lê diretamente campos e estados de outra, e aplica regras fora do “dono” do conceito.
- Melhor direção (conceitual): em vez de “inspecionar” o Pedido, peça uma capacidade do Pedido (ou do conceito responsável), como “podeEnviar()”.

Isso reduz acoplamento porque a regra fica concentrada e a representação interna pode mudar sem quebrar consumidores.

#### Exemplo 2 — Acoplamento por dependência em cascata
- Cenário: “Tela” chama “Serviço”, que chama “Gerenciador”, que chama “Utilitário”, que chama “Banco”… e cada camada conhece detalhes da próxima.
- Melhor direção: reduzir o “túnel de detalhes” e depender de um **ponto de entrada** mais estável (um “papel” claro), evitando que a camada de cima precise acompanhar mudanças internas nas de baixo.

### 4) Casos de borda (Edge Cases)
- **Acoplamento necessário (e saudável)**: algumas dependências são desejáveis quando apontam para conceitos estáveis do domínio. Reduzir isso demais pode gerar indireção inútil.
- **Baixo acoplamento com baixa coesão**: dá para “baixar acoplamento” jogando responsabilidades em classes genéricas (ex.: “Utils”, “Manager”), mas isso costuma piorar a qualidade do modelo.
- **Otimização prematura**: criar muitas abstrações para “prever mudanças” aumenta complexidade e pode piorar o acoplamento cognitivo.

### 5) Erros comuns
- **Confundir baixo acoplamento com “muitas interfaces”**: abstração sem um motivo claro vira ruído.
- **Espalhar regra de negócio**: múltiplos lugares aplicando a mesma regra cria dependências invisíveis.
- **Introduzir um “Deus” (God Object)**: um objeto central que conhece tudo reduz dependências entre os outros, mas cria um acoplamento gigante com ele.
- **Ignorar a direção da dependência**: depender de algo instável (detalhes) é mais caro do que depender de algo estável (conceitos/contratos).

### 6) Boas práticas
- **Dependa de responsabilidades, não de detalhes**: prefira pedir operações (comportamento) ao invés de ler estrutura interna.
- **Concentre regras onde o conceito “vive”**: evite “regras órfãs”.
- **Use contratos/papéis estáveis**: quando precisar variar implementações, dependa do papel (o que faz), não do concreto (como faz).
- **Proteja fronteiras**: defina limites claros entre partes (módulos/contexts) para evitar “vazamento” de representações.
- **Equilibre com coesão**: reduzir acoplamento não pode destruir o agrupamento natural de responsabilidades.

### 7) Resumo da aula
- **Acoplamento** mede dependência entre partes; alto acoplamento aumenta custo e risco de mudança.
- As causas mais comuns envolvem **conhecer detalhes internos**, **dependências em cascata** e **regras espalhadas**.
- Busque **dependências pequenas e estáveis**, mantendo o equilíbrio com **alta coesão**.

### 8) Exercício
Escolha um domínio simples (ex.: “Pedido e Entrega”, “Reserva e Cancelamento”, ou “Assinatura e Cobrança”) e faça:
- Liste **3 conceitos**.
- Para cada conceito, escreva **2 responsabilidades**.
- Identifique **2 pontos de possível acoplamento alto** e proponha **uma forma de reduzir** esse acoplamento.

### Resposta (modelo)
Domínio escolhido: **Pedido e Entrega** (e-commerce).

**Conceitos**
- **Pedido**
- **Pagamento**
- **Entrega**

**Responsabilidades (2 por conceito)**
- **Pedido**
  - Manter o estado do pedido (ex.: criado, pago, separado, enviado, cancelado).
  - Garantir regras de transição do pedido (ex.: não pode ser enviado se não estiver pago).
- **Pagamento**
  - Confirmar a autorização/captura do pagamento.
  - Registrar o resultado do pagamento (aprovado, recusado, estornado) com seus motivos.
- **Entrega**
  - Planejar o envio (selecionar método, prazo, transportadora).
  - Atualizar e comunicar o rastreio (postado, em trânsito, entregue, devolvido).

**2 pontos de possível acoplamento alto e mitigação**
1) **Entrega “olha por dentro” de Pagamento** para decidir se pode postar (ex.: lê flags/campos internos do Pagamento, entende todos os estados e regras).
   - **Redução de acoplamento**: a Entrega não deve depender de detalhes internos do Pagamento. Em vez disso, o fluxo deve perguntar ao “dono” da regra de envio (muitas vezes o **Pedido**) algo como “este pedido está liberado para envio?” (comportamento/decisão encapsulada). Assim, se os estados de pagamento mudarem, apenas o conceito responsável precisa mudar.

2) **UI/Aplicação espalha a regra “pode enviar”** (vários lugares repetem checks, cada um com uma versão diferente).
   - **Redução de acoplamento**: concentrar a regra em um ponto do modelo (ex.: no Pedido ou em uma política de domínio apropriada), e fazer as outras partes apenas consumirem a decisão. Isso evita dependências invisíveis e reduz o custo de mudança da regra.

### 9) Opções de próximo passo
1. Fazer uma pergunta sobre a resposta
2. Marcar aula como feita
3. Snapshot de aula (com resposta)
4. Realizar commit e push ou merge
