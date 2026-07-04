---
lesson_number: "8"
lesson_name: "What is Knowledge Crunching"
captured_date: 2026-07-04
course: modelagem-de-dominio-ddd
---

# Aula 8 — What is Knowledge Crunching

**Módulo 2 — Knowledge Crunching**  
**Objetivo:** Entender o processo geral de Knowledge Crunching.

---

## 1. Introdução

Nesta aula você vai aprender o que é **Knowledge Crunching** — o processo de transformar informação bruta do domínio em conceitos formais que podem orientar o software.

Isso importa porque, até aqui, você já entendeu *por que* modelar (Módulo 1) e *que tipo de conhecimento* precisa ser capturado (explícito vs. implícito). Agora entra a pergunta prática: **como** esse conhecimento sai da cabeça dos especialistas e vira um modelo utilizável?

Knowledge Crunching é exatamente essa ponte. Eric Evans cunhou o termo em *Domain-Driven Design* para descrever a atividade colaborativa e iterativa de "mastigar" o conhecimento do domínio até que conceitos claros emergem. Você vai usar isso em toda fase de discovery: entrevistas, workshops, refinamento de glossários e validação de modelos com especialistas.

---

## 2. Teoria

### O que é Knowledge Crunching?

De forma simples: **Knowledge Crunching é o processo de converter conhecimento disperso, tácito e informal em conceitos explícitos, nomeados e testáveis.**

Pense numa fruta dura: o conhecimento bruto do domínio chega assim — entrevistas longas, documentos incompletos, regras contraditórias, termos usados de formas diferentes. O crunching é o ato de **processar** essa matéria-prima até extrair o que realmente importa.

```
Informação bruta          Knowledge Crunching          Modelo de domínio
─────────────────    →    (processo colaborativo)   →   ─────────────────
entrevistas                  perguntar                   conceitos nomeados
documentos                   escutar                     regras explícitas
observação                   desafiar                    linguagem ubíqua
suposições                   refinar                     fronteiras claras
```

### Não é uma etapa única — é um ciclo

Knowledge Crunching **não acontece uma vez** no início do projeto. É um ciclo contínuo que se repete conforme o entendimento amadurece — conectando diretamente ao **Model Evolution Cycle** que você estudou na Aula 6.

O ciclo básico tem quatro movimentos:

1. **Capturar** — reunir informação (entrevistas, documentos, observação)
2. **Destilar** — separar o essencial do ruído; identificar candidatos a conceitos
3. **Formalizar** — dar nomes, definir responsabilidades, registrar regras
4. **Validar** — testar o entendimento com especialistas e ajustar

Depois da validação, o ciclo recomeça: novas perguntas surgem, ambiguidades aparecem, o modelo evolui.

### Quem participa?

Knowledge Crunching é **colaborativo**. Não é trabalho solitário do desenvolvedor.

| Papel | Contribuição |
|-------|-------------|
| **Especialista de domínio** | Fornece o conhecimento real, valida o entendimento |
| **Desenvolvedor/analista** | Faz perguntas, estrutura conceitos, detecta lacunas |
| **Outros stakeholders** | Trazem perspectivas complementares (operações, compliance, etc.) |

O desenvolvedor atua como **analista** (Aula 3): não apenas registra o que ouve, mas questiona, propõe estruturas e expõe suposições implícitas.

### O que entra e o que sai

**Entrada (matéria-prima):**
- Conversas com especialistas
- Documentos existentes (manuais, contratos, relatórios)
- Observação de processos reais
- Sistemas legados e seus comportamentos
- Dúvidas e suposições da equipe técnica

**Saída (produtos do crunching):**
- **Glossário** — termos do domínio com definições acordadas
- **Conceitos candidatos** — entidades, valores, processos identificados
- **Regras explícitas** — invariantes e políticas documentadas
- **Perguntas em aberto** — o que ainda não se sabe
- **Modelos iniciais** — diagramas, mapas, esboços (não precisam ser perfeitos)

### A conexão com conhecimento implícito

Na Aula 4 você aprendeu que muito conhecimento de domínio é **implícito** — vive na cabeça e nos hábitos dos especialistas. Knowledge Crunching é o **mecanismo** para torná-lo explícito.

Cada rodada de crunching tenta responder: *"O que vocês sabem mas nunca escreveram?"*

### Knowledge Crunching ≠ documentação

Um erro comum é confundir crunching com "documentar tudo". Não é isso.

| Documentação tradicional | Knowledge Crunching |
|--------------------------|---------------------|
| Registra o que já existe | **Descobre** o que existe |
| Foco em completude | Foco em **clareza e precisão** |
| Produzida por uma pessoa | **Colaborativa** com especialistas |
| Estática | **Iterativa** — evolui com feedback |
| Descreve processos | **Extrai conceitos** para modelagem |

O objetivo não é um manual de 200 páginas. É um **modelo conceitual** que a equipe entende e que o software pode refletir.

---

## 3. Exemplos Simples

### Exemplo 1 — Loja de aluguel de equipamentos

**Matéria-prima (entrevista):**

> "Quando o cliente pega o equipamento, a gente anota na ficha. Se ele devolver atrasado, cobra multa. Ah, e equipamento quebrado na devolução é caso especial — depende se foi mau uso ou desgaste normal."

**Após uma rodada de Knowledge Crunching:**

| Conceito | Definição provisória |
|----------|---------------------|
| **Locação** | Contrato temporário de uso de um equipamento por um cliente |
| **Devolução** | Evento em que o cliente retorna o equipamento ao fim do período |
| **Multa por atraso** | Cobrança aplicada quando a devolução ocorre após a data acordada |
| **Inspeção de devolução** | Avaliação do estado do equipamento no momento da devolução |

**Regras emergentes:**
- Toda locação tem data de devolução prevista
- Multa só se aplica após a data prevista
- Estado do equipamento na devolução determina responsabilidade do cliente

**Perguntas em aberto:**
- Como se distingue "mau uso" de "desgaste normal"?
- A multa é fixa ou proporcional aos dias de atraso?

Note que o crunching **não resolveu tudo** — mas transformou uma narrativa confusa em estrutura explorável.

### Exemplo 2 — Sistema de agendamento médico

**Matéria-prima (observação + conversa):**

> "A recepcionista sempre encaixa emergências. O médico odeia quando cancelam em cima da hora. Tem consulta que é retorno e tem que ser com o mesmo médico."

**Após crunching:**

```
Conceitos identificados:
├── Consulta (agendamento de atendimento)
├── Retorno (consulta de continuidade com mesmo médico)
├── Cancelamento (remoção de consulta agendada)
└── Encaixe (inserção de consulta fora da agenda regular)

Regras parciais:
- Retorno deve ser com o mesmo médico da consulta original
- Cancelamento "em cima da hora" tem consequência (a definir)
- Encaixe é exceção, não regra
```

O crunching revelou que **"consulta"** e **"retorno"** podem ser conceitos distintos — algo que ninguém havia articulado explicitamente.

### Exemplo 3 — O que acontece em uma sessão típica

Uma sessão de Knowledge Crunching de 1 hora pode seguir este fluxo:

```
1. Contextualizar (5 min)
   "Hoje vamos entender o processo de devolução"

2. Explorar (25 min)
   Especialista descreve; analista faz perguntas

3. Destilar (15 min)
   Juntos, listam conceitos e regras na lousa

4. Validar (10 min)
   "Isso está correto? O que falta? O que está errado?"

5. Registrar (5 min)
   Anotar glossário, perguntas abertas, próximos passos
```

---

## 4. Casos Limites

### Quando não há especialista disponível

Às vezes o especialista de domínio não está acessível (saiu da empresa, está sobrecarregado). Nesse caso:
- Use documentos existentes como ponto de partida
- Marque tudo como **hipótese** até validar
- Priorize perguntas para a próxima sessão disponível

Crunching sem validação produz modelos frágeis.

### Quando especialistas discordam

Dois especialistas podem descrever o mesmo processo de formas diferentes. Isso **não é falha** — é informação valiosa. A discordância revela:
- Ambiguidade no domínio (regra não formalizada)
- Contextos diferentes (departamentos com regras distintas)
- Conhecimento desatualizado (um deles está errado)

O crunching deve **registrar a divergência**, não escondê-la.

### Quando o domínio é enorme

Em domínios grandes (ERP, saúde, banca), não dá para fazer crunching de tudo de uma vez. Estratégia:
- Comece pelo **core domain** — a parte que mais importa
- Faça crunching por **subprocesso**, não pelo domínio inteiro
- Aceite que o glossário cresce incrementalmente

### Quando a informação é contraditória

Documentos dizem uma coisa; o especialista diz outra; o sistema legado faz uma terceira. Priorize:
1. O que o especialista diz que **deveria** acontecer (regra de negócio)
2. O que o sistema legado **realmente** faz (comportamento atual)
3. Documentos como referência, não como verdade absoluta

Registre as três versões e busque resolução.

---

## 5. Erros Comuns

### Tratar crunching como fase que "termina"

**Erro:** "Já fizemos o discovery, agora é só implementar."

**Realidade:** novos conhecimentos surgem durante implementação, testes e uso real. O crunching continua.

### Registrar sem questionar

**Erro:** anotar tudo que o especialista diz sem desafiar.

**Correção:** pergunte *"E se...?"*, *"Sempre?"*, *"Quem decide?"*. O papel do analista é expor suposições.

### Pular a validação

**Erro:** construir glossário sozinho e apresentar pronto.

**Correção:** valide frequentemente. Mostre rascunhos. *"É isso que você quis dizer?"*

### Confundir quantidade com qualidade

**Erro:** glossário com 200 termos, nenhum bem definido.

**Correção:** prefira 15 conceitos claros a 150 vagos. Profundidade antes de amplitude.

### Ignorar o que não foi dito

**Erro:** focar só no que o especialista verbaliza.

**Correção:** observe o que ele **faz** mas não menciona. Muitas regras implícitas aparecem na prática, não na conversa.

---

## 6. Boas Práticas

1. **Comece pelo fluxo, não pelos dados** — entenda o que acontece (processos, eventos) antes de listar entidades e campos.

2. **Use a linguagem do especialista** — não traduza para termos técnicos durante o crunching. O glossário nasce da fala deles.

3. **Registre perguntas em aberto** — é tão valioso saber o que *não* se sabe quanto saber o que se sabe.

4. **Valide cedo e frequentemente** — mostre rascunhos a cada sessão. Modelos que ficam sem validação por semanas costumam estar errados.

5. **Trabalhe em ciclos curtos** — sessões de 45–60 minutos com entregáveis claros (glossário parcial, diagrama, lista de regras) são mais produtivas que maratonas.

6. **Mantenha um artefato vivo** — glossário, mapa de conceitos ou board compartilhado que evolui a cada rodada.

7. **Conecte crunching ao código** — quando possível, teste o entendimento implementando um caso simples. O código expõe lacunas que a conversa não revelou.

---

## 7. Resumo da Aula

- **Knowledge Crunching** é o processo colaborativo de transformar conhecimento bruto do domínio em conceitos explícitos e utilizáveis.
- É um **ciclo** (capturar → destilar → formalizar → validar), não uma etapa única.
- Envolve **especialistas e desenvolvedores** trabalhando juntos — o dev atua como analista.
- Produz glossários, conceitos candidatos, regras e perguntas em aberto — não documentação volumosa.
- É o mecanismo prático para tornar **conhecimento implícito em explícito**.
- Discordâncias entre especialistas e lacunas de informação são **dados valiosos**, não problemas a esconder.

---

## 8. Exercício

Imagine que você está começando o Knowledge Crunching para um **sistema de biblioteca universitária**. Um bibliotecário diz o seguinte em uma entrevista inicial:

> *"O aluno pega o livro e a gente registra. Ele tem 14 dias pra devolver. Se atrasar, não pode pegar outro até quitar. Livros raros são só para professores. Ah, e tem reserva — quando o livro está emprestado, o aluno pode reservar e avisamos quando voltar."*

**Sua tarefa:**

1. Liste pelo menos **5 conceitos candidatos** que você identificaria nessa fala.
2. Escreva **2 regras de negócio** que conseguiu extrair (mesmo que parciais).
3. Liste **3 perguntas em aberto** que você faria ao bibliotecário na próxima sessão para refinar o entendimento.

Não precisa resolver tudo — o objetivo é praticar a destilação inicial, que é o coração do Knowledge Crunching.

---

## Resposta do Exercício

### 1. Conceitos candidatos (5+)

| Conceito | Por que surgiu na fala |
|----------|------------------------|
| **Empréstimo** | "O aluno pega o livro e a gente registra" — ação central do domínio |
| **Devolução** | "14 dias pra devolver" — evento que encerra o empréstimo |
| **Usuário / Aluno** | Quem pode pegar livros (com restrições) |
| **Livro** | O item que circula na biblioteca |
| **Reserva** | "Quando o livro está emprestado, o aluno pode reservar" |
| **Multa / Quitação** | "Não pode pegar outro até quitar" — penalidade por atraso |
| **Livro raro** | Categoria especial com regra diferente de empréstimo |
| **Notificação** | "Avisamos quando voltar" — aviso de disponibilidade |

Cinco já bastam; os demais mostram que o crunching pode ir além do óbvio.

---

### 2. Regras de negócio (2)

**Regra 1 — Prazo de empréstimo**
> Todo empréstimo tem prazo máximo de **14 dias** para devolução.

**Regra 2 — Bloqueio por pendência**
> Um aluno com empréstimo em atraso **não pode realizar novo empréstimo** até quitar a pendência.

**Bônus (regra parcial identificada):**
> Livros classificados como **raros** só podem ser emprestados por **professores**.

---

### 3. Perguntas em aberto (3)

1. **O que significa "quitar"?** É pagar multa? Devolver o livro atrasado? Os dois?

2. **Como funciona a reserva na prática?** Quantas reservas por livro? Por quanto tempo a reserva vale? Quem tem prioridade se houver fila?

3. **Quem define se um livro é "raro"?** Existe uma categoria formal? Professores têm prazo diferente de 14 dias?

Outras perguntas válidas:
- Aluno e professor são tipos de usuário distintos, com regras diferentes?
- O que acontece no 15º dia — multa fixa, por dia, ou só bloqueio?
- "Avisamos quando voltar" — por e-mail, app, ou outro canal?

---

### O que essa resposta demonstra

O exercício pede **destilação inicial**, não um modelo fechado. Uma boa resposta:

- Extrai **conceitos nomeados** da linguagem do especialista (empréstimo, reserva, quitar)
- Registra **regras explícitas** mesmo quando incompletas
- Expõe **lacunas** em vez de inventar detalhes

Isso é exatamente o movimento capturar → destilar → formalizar → validar da aula.
