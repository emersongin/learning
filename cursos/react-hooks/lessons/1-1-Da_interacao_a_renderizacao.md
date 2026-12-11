---
module_number: 1
lesson_in_module: 1
lesson_number: 1-1
lesson_name: Da interação à renderização
captured_date: 2026-12-10
course: react-hooks
---

# Aula 1 — Da interação à renderização

## Introdução

Neste primeiro tópico, vamos construir as interações do gerenciador de tarefas: adicionar, manipular a lista e, depois, editar em um modal. Hoje vamos focar em **como uma ação do usuário modifica o que aparece na tela**.

Imagine um campo para escrever uma tarefa e um botão para adicioná-la. Precisamos guardar tanto o texto digitado quanto as tarefas cadastradas. Além disso, o React precisa saber quando mostrar os novos valores.

É essa necessidade que vamos resolver com `useState`.

## Teoria — a ideia básica

Um componente React é uma função que descreve uma parte da interface usando JSX, uma sintaxe parecida com HTML dentro do JavaScript.

Quando o React executa essa função para calcular a interface, acontece uma **renderização**.

Uma variável comum pode guardar um valor, mas alterá-la não solicita uma renderização:

```jsx
function TaskCounter() {
  let count = 0;

  function handleClick() {
    count = count + 1;
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

Ao clicar, a variável muda dentro daquela execução, mas o React não recebe uma solicitação para atualizar a interface. Além disso, uma nova execução da função criaria novamente essa variável com zero.

O estado resolve as duas necessidades: **preserva informação entre renderizações e permite solicitar uma nova renderização**.

```jsx
import { useState } from 'react';

function TaskCounter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

A chamada retorna dois elementos:

- `count`: o valor do estado naquela renderização.
- `setCount`: a função usada para solicitar sua atualização.

O zero é o valor inicial. Nas próximas renderizações, o React fornece o estado que está guardando.

Observe também que passamos a função ao evento. Ela será executada quando ocorrer o clique:

```jsx
<button onClick={handleClick}>Adicionar</button>
```

## Teoria — aplicando ao gerenciador de tarefas

No projeto preparado na aula anterior, use o exemplo abaixo em `src/App.jsx`. Ele reúne três situações: digitar, adicionar e apresentar tarefas.

```jsx
import { useState } from 'react';

function TaskItem({ title }) {
  return <li>{title}</li>;
}

export default function App() {
  const [title, setTitle] = useState('');
  const [tasks, setTasks] = useState([]);

  function handleAddTask(event) {
    event.preventDefault();

    const trimmedTitle = title.trim();

    if (trimmedTitle === '') {
      return;
    }

    const newTask = {
      id: crypto.randomUUID(),
      title: trimmedTitle,
    };

    setTasks([...tasks, newTask]);
    setTitle('');
  }

  return (
    <main>
      <h1>Minhas tarefas</h1>

      <form onSubmit={handleAddTask}>
        <label htmlFor="task-title">Nova tarefa</label>

        <input
          id="task-title"
          value={title}
          onChange={(event) => setTitle(event.target.value)}
        />

        <button type="submit">Adicionar</button>
      </form>

      <ul>
        {tasks.map((task) => (
          <TaskItem key={task.id} title={task.title} />
        ))}
      </ul>
    </main>
  );
}
```

**Ao digitar**, o evento de alteração fornece o conteúdo do campo. Chamamos o setter para guardar esse conteúdo:

```jsx
onChange={(event) => setTitle(event.target.value)}
```

O React renderiza novamente o componente com o novo título. Como o campo recebe esse estado em `value`, seu conteúdo fica ligado ao estado. Chamamos isso de **campo controlado**.

**Ao enviar o formulário**, o navegador normalmente recarregaria a página. O `preventDefault` impede esse comportamento. Depois, retiramos os espaços das extremidades e rejeitamos um título vazio.

Para adicionar a tarefa, criamos uma nova lista contendo as anteriores e a nova:

```jsx
setTasks([...tasks, newTask]);
setTitle('');
```

O operador de espalhamento copia os elementos existentes. O segundo setter limpa o campo.

**Ao apresentar a lista**, o `map` produz um componente para cada tarefa:

```jsx
<TaskItem key={task.id} title={task.title} />
```

O título é uma **prop**: uma informação que o componente pai entrega ao filho. Já `key` é uma identificação usada pelo React para acompanhar cada item.

No navegador, o resultado esperado é: digitar um título, adicionar, visualizar a tarefa e encontrar o campo vazio novamente. Um título composto apenas por espaços não entra na lista.

## Teoria — cada renderização tem seus valores

O setter não altera a variável que sua função já está usando:

```jsx
function handleClick() {
  setCount(count + 1);

  console.log(count);
}
```

Se o contador daquela renderização era zero, o log mostra zero. O setter solicita uma atualização; a próxima renderização recebe o novo valor.

A função do evento continua enxergando os valores da renderização em que foi criada.

**Ponto mais difícil:** atualizar o estado não reescreve os valores da execução atual. Pense em uma fotografia: solicitar uma nova foto não modifica a foto que você já está segurando.

## Casos especiais

Se você solicitar o mesmo valor que o estado já possui, o React pode dispensar a atualização da interface. Também é esperado perder nossas tarefas ao atualizar a página: nesta aula, elas ficam apenas na memória.

Renderizar novamente significa recalcular a descrição da interface; isso não implica recriar todos os elementos no navegador.

## Erros comuns

Não execute o handler ao montar o JSX:

```jsx
// Incorreto: executa durante a renderização.
<button onClick={handleClick()}>Adicionar</button>

// Correto: entrega a função ao evento.
<button onClick={handleClick}>Adicionar</button>
```

Também não chame `useState` dentro de condições, loops ou handlers. Nesta aula, mantenha os Hooks no topo do componente, antes de retornos condicionais.

## Boas práticas

Guarde em estado aquilo que precisa persistir e influenciar a interface. Para valores temporários de uma operação, como o título sem espaços, uma variável local é suficiente.

Mantenha as ações do usuário nos handlers e use identificadores estáveis para os itens da lista.

## Resumo da aula

A interação executa um handler. O handler solicita mudanças no estado. O React renderiza o componente com os novos valores e atualiza a interface conforme necessário.

### Termos-chave

| Termo | Significado e uso |
|-------|------------------|
| Componente | Função que descreve parte da interface. Usamos para organizar a tela. |
| JSX | Sintaxe para descrever elementos no JavaScript. Usamos no retorno dos componentes. |
| Estado | Informação preservada pelo React. Usamos para o texto e as tarefas. |
| Setter | Função que solicita atualização do estado. Usamos nos handlers. |
| Renderização | Execução do componente para calcular a interface. Acontece inicialmente e pode acontecer após atualizações. |
| Prop | Informação entregue pelo pai ao filho. Usamos para passar o título da tarefa. |
| Hook | Função como `useState` que oferece recursos do React. Chamamos no topo do componente. |

## Esclarecimentos posteriores

### Por que o campo controlado não entra em loop

Não fica em loop porque **atualizar o `value` pelo React não dispara o `onChange` novamente**.

1. Você digita no campo.
2. O `onChange` executa e solicita a atualização do estado.
3. O React renderiza novamente e passa o novo estado para o `value`.
4. O campo mostra esse valor e o processo termina, aguardando outra digitação.

O `onChange` responde à alteração feita pelo usuário; ele não executa simplesmente porque o componente renderizou novamente.

### Campo não controlado e useRef

Pode ser uma boa escolha se você só precisar ler o texto ao enviar o formulário. Nesse caso, o campo pode ser **não controlado**: o navegador mantém o texto, e o `useRef` permite acessá-lo sem atualizar estado a cada tecla.

Mas, se a interface precisa reagir enquanto você digita — mostrar validação, filtrar tarefas ou habilitar o botão —, o `useState` costuma ser mais adequado.

Você também pode manter o estado dentro de um componente de formulário. Assim, digitar solicita uma renderização desse componente, sem solicitar uma renderização do pai e dos componentes irmãos.

No nosso exemplo, `useState` faz sentido para aprender o campo controlado; `useRef` também seria viável se o texto só fosse necessário no envio.
