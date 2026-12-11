---
module_number: 1
lesson_in_module: 2
lesson_number: 1-2
lesson_name: Atualizando listas e calculando valores
captured_date: 2026-12-10
course: react-hooks
---

# Aula 2 — Atualizando listas e calculando valores

Na aula anterior, adicionamos tarefas usando estado. Agora vamos completar, remover e filtrar essas tarefas.

O desafio é manter a lista consistente: ao concluir uma tarefa, precisamos atualizar sua informação sem alterar diretamente os objetos que pertencem ao estado atual.

## Teoria — preserve o estado anterior

Imagine que cada tarefa agora tem este formato:

```jsx
const newTask = {
  id: crypto.randomUUID(),
  title: trimmedTitle,
  completed: false,
};
```

A propriedade `completed` indica se ela está concluída. Acrescente essa propriedade na criação da tarefa da aula anterior.

Pode parecer natural encontrar a tarefa e modificar sua propriedade diretamente. Mas o estado deve ser tratado como somente leitura: produzimos uma nova versão e entregamos ao setter.

Isso é uma **atualização imutável**. Você preserva os dados anteriores e cria os novos dados necessários.

## Removendo uma tarefa

Para remover, produzimos uma lista contendo apenas as tarefas que devem permanecer:

```jsx
function handleRemoveTask(id) {
  setTasks((previousTasks) =>
    previousTasks.filter((task) => task.id !== id)
  );
}
```

O `filter` cria uma nova lista. A tarefa cujo identificador corresponde ao recebido fica de fora.

Há uma novidade no setter: passamos uma função.

```jsx
setTasks((previousTasks) => {
  return /* próximo estado */;
});
```

Essa função recebe o estado pendente mais recente e devolve o próximo. É útil quando **o próximo valor depende do anterior**.

Também podemos aplicar esse formato ao cadastro:

```jsx
setTasks((previousTasks) => [...previousTasks, newTask]);
```

## Concluindo uma tarefa

Agora precisamos preservar a lista e substituir apenas o objeto da tarefa alterada:

```jsx
function handleToggleTask(id) {
  setTasks((previousTasks) =>
    previousTasks.map((task) =>
      task.id === id
        ? { ...task, completed: !task.completed }
        : task
    )
  );
}
```

O `map` percorre a lista e produz outra:

- Para a tarefa escolhida, criamos um objeto com as propriedades anteriores e invertemos `completed`.
- Para as demais, retornamos o objeto existente.

Não precisamos copiar todos os objetos. Copiamos o caminho que sofreu alteração: a lista e a tarefa modificada.

Para disponibilizar as ações, adapte o item:

```jsx
function TaskItem({ task, onToggle, onRemove }) {
  return (
    <li>
      <label>
        <input
          type="checkbox"
          checked={task.completed}
          onChange={() => onToggle(task.id)}
        />
        {task.title}
      </label>
      <button type="button" onClick={() => onRemove(task.id)}>
        Remover
      </button>
    </li>
  );
}
```

No componente pai, passe os dados e as funções:

```jsx
{tasks.map((task) => (
  <TaskItem
    key={task.id}
    task={task}
    onToggle={handleToggleTask}
    onRemove={handleRemoveTask}
  />
))}
```

Ao marcar a caixa, a tarefa muda de estado. Ao remover, desaparece da lista.

## Um passo além — o que precisa ser estado?

Queremos um filtro para mostrar todas, pendentes ou concluídas. A escolha do usuário precisa ser guardada:

```jsx
const [filter, setFilter] = useState('all');
```

Mas a lista filtrada pode ser calculada usando os estados existentes, dentro do componente, antes do retorno:

```jsx
const visibleTasks = tasks.filter((task) => {
  if (filter === 'pending') return !task.completed;
  if (filter === 'completed') return task.completed;
  return true;
});

const completedCount = tasks.filter(
  (task) => task.completed
).length;
```

Esses são **valores derivados**. Não precisam de estados próprios, pois podem ser obtidos a partir das tarefas e do filtro.

Acrescente o seletor e o contador na interface:

```jsx
<select
  value={filter}
  onChange={(event) => setFilter(event.target.value)}
>
  <option value="all">Todas</option>
  <option value="pending">Pendentes</option>
  <option value="completed">Concluídas</option>
</select>

<p>
  {completedCount} de {tasks.length} concluídas
</p>
```

Na apresentação da lista, troque a coleção percorrida:

```jsx
{visibleTasks.map((task) => (
  <TaskItem
    key={task.id}
    task={task}
    onToggle={handleToggleTask}
    onRemove={handleRemoveTask}
  />
))}
```

O comportamento esperado: concluir uma tarefa atualiza o contador; se o filtro estiver em “Pendentes”, ela também desaparece daquela visualização.

**Ponto mais difícil:** separar informação armazenada de informação calculada. As tarefas são os registros; o contador é como o total de uma nota de compra: você calcula a partir dos itens.

## Casos especiais

Duas atualizações baseadas no mesmo valor capturado podem produzir um resultado inesperado:

```jsx
setCount(count + 1);
setCount(count + 1);
```

Se ambas enxergam zero, ambas solicitam um. Para acumular duas atualizações, use:

```jsx
setCount((previousCount) => previousCount + 1);
setCount((previousCount) => previousCount + 1);
```

Cada função recebe o resultado pendente da anterior. Mantenha essas funções puras: apenas calcule e retorne o estado.

## Erros comuns

Copiar a lista e depois alterar um objeto existente ainda modifica o estado anterior:

```jsx
// Evite: o objeto continua sendo compartilhado.
const nextTasks = [...tasks];
nextTasks[0].completed = true;
```

Também evite manter um estado separado para o contador: seria outra informação para sincronizar a cada cadastro, conclusão e remoção.

## Boas práticas

Use o setter funcional quando depender do estado anterior. Ao atualizar coleções, crie novas listas e copie os objetos alterados. Calcule durante a renderização aquilo que já pode ser obtido dos estados existentes.

## Resumo e termos-chave

| Termo | Significado e uso |
|---|---|
| Imutabilidade | Preservar os dados existentes ao produzir uma atualização. Usamos para alterar listas e objetos do estado. |
| Setter funcional | Função que calcula o próximo estado a partir do anterior. Usamos nas ações sobre tarefas. |
| Valor derivado | Resultado calculado a partir de outros dados. Usamos para a lista visível e o contador. |
| `filter` | Produz uma lista com os itens que atendem à condição. Usamos para remover e filtrar. |
| `map` | Produz uma lista transformando cada item. Usamos para substituir a tarefa modificada. |
