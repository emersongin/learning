---
module_number: 1
lesson_in_module: 3
lesson_number: 1-3
lesson_name: Editando tarefas em um modal
captured_date: 2026-12-10
course: react-hooks
---

# Aula 3 — Editando tarefas em um modal

Já adicionamos, concluímos e removemos tarefas. Agora precisamos editar uma tarefa sem perder a possibilidade de cancelar.

Imagine abrir “Estudar React”, digitar outro título e clicar em **Cancelar**. Se cada tecla já modificasse a lista, cancelar exigiria recuperar o valor antigo.

Vamos resolver isso com um **rascunho local**: o formulário guarda a edição temporária e só altera a tarefa quando você salva.

## Teoria — dois valores com responsabilidades diferentes

Durante a edição, teremos:

- O título salvo, que pertence à lista.
- O título em edição, que pertence ao formulário.

Esse rascunho precisa de estado porque muda enquanto você digita e aparece na interface.

Crie o componente abaixo fora da função do componente pai, no mesmo arquivo ou em um arquivo separado:

```jsx
function TaskEditor({ task, onSave, onCancel }) {
  const [draftTitle, setDraftTitle] = useState(task.title);

  function handleSubmit(event) {
    event.preventDefault();

    const title = draftTitle.trim();

    if (title === '') {
      return;
    }

    onSave(task.id, title);
  }

  return (
    <dialog open aria-labelledby="edit-task-title">
      <h2 id="edit-task-title">Editar tarefa</h2>

      <form onSubmit={handleSubmit}>
        <label htmlFor="edit-title">Título</label>

        <input
          id="edit-title"
          value={draftTitle}
          onChange={(event) => setDraftTitle(event.target.value)}
        />

        <button type="submit">Salvar</button>

        <button type="button" onClick={onCancel}>
          Cancelar
        </button>
      </form>
    </dialog>
  );
}
```

O diálogo acima serve para estudar o formulário; uma experiência modal completa também exige cuidar de foco e interação com o fundo.

Ao digitar, apenas o estado do editor muda. A lista continua com o título salvo.

Ao cancelar, chamamos a função recebida do pai. Ao salvar, entregamos o identificador e o novo título ao pai.

**O rascunho permite editar sem comprometer imediatamente o dado salvo.**

## Teoria — abrindo e salvando

Dentro do componente pai, guarde o identificador da tarefa selecionada:

```jsx
const [editingTaskId, setEditingTaskId] = useState(null);

const editingTask = tasks.find(
  (task) => task.id === editingTaskId
);
```

Não precisamos guardar outro objeto de tarefa no estado: podemos encontrá-lo na lista usando o identificador.

A função de salvar reutiliza a atualização imutável da aula anterior:

```jsx
function handleSaveTask(id, title) {
  setTasks((previousTasks) =>
    previousTasks.map((task) =>
      task.id === id ? { ...task, title } : task
    )
  );

  setEditingTaskId(null);
}
```

Para abrir o editor, acrescente uma prop ao componente de item:

```jsx
function TaskItem({ task, onToggle, onRemove, onEdit }) {
  // Mantenha o restante do componente.
}
```

Dentro do item, junto aos outros botões, acrescente:

```jsx
<button type="button" onClick={() => onEdit(task.id)}>
  Editar
</button>
```

Na lista do pai, passe a ação:

```jsx
<TaskItem
  key={task.id}
  task={task}
  onToggle={handleToggleTask}
  onRemove={handleRemoveTask}
  onEdit={setEditingTaskId}
/>
```

Por fim, no JSX do pai, fora do formulário de cadastro, apresente o editor quando existir uma tarefa selecionada:

```jsx
{editingTask && (
  <TaskEditor
    key={editingTask.id}
    task={editingTask}
    onSave={handleSaveTask}
    onCancel={() => setEditingTaskId(null)}
  />
)}
```

Agora o comportamento esperado é:

1. Abrir uma tarefa preenche o campo.
2. Digitar altera apenas o rascunho.
3. Cancelar fecha sem alterar a lista.
4. Salvar atualiza a lista e fecha o editor.

**Salvar confirma o rascunho; cancelar simplesmente encerra sua edição.**

## Um passo além — renderizar novamente não reinicia o estado

Esta linha merece atenção:

```jsx
const [draftTitle, setDraftTitle] = useState(task.title);
```

O título recebido inicializa o estado **quando aquela instância do editor é montada**.

Se o componente renderizar novamente, o React mantém o estado existente. Ele não substitui o rascunho pelo título da prop a cada renderização.

Isso é útil: uma atualização no pai não deve apagar aquilo que você está digitando.

Mas existe uma consequência: se o mesmo editor passar a receber outra tarefa mantendo sua identidade, o rascunho anterior pode continuar.

É por isso que usamos a identificação da tarefa como chave:

```jsx
<TaskEditor key={editingTask.id} task={editingTask} />
```

Ao mudar a chave, o React trata o editor como uma nova instância, descartando o estado anterior e inicializando o novo.

**Ponto mais difícil:** o estado pertence à identidade do componente na árvore. Pense em um armário: renderizar novamente é olhar a mesma gaveta; mudar a chave é trocar de gaveta.

## Casos especiais — fechar pode significar coisas diferentes

| Como o editor é tratado | O que acontece com o rascunho |
|---|---|
| É removido do JSX ao fechar | Seu estado é descartado. |
| Continua montado, apenas escondido | Seu estado é preservado. |
| Recebe outra tarefa com uma chave diferente | O estado é reiniciado para essa tarefa. |

No nosso exemplo, cancelar remove o editor do JSX. Ao reabrir, uma nova instância começa com o título salvo.

Portanto, **esconder e desmontar têm efeitos diferentes sobre o estado**.

## Erros comuns

Não declare o componente editor dentro da função do pai. Isso cria uma nova função de componente a cada execução do pai e pode provocar perda de estado.

Também não gere uma chave aleatória durante a renderização: ela faria o React recriar o editor repetidamente.

E não altere a tarefa da lista a cada tecla se o comportamento desejado é permitir cancelar.

## Boas práticas

Mantenha o rascunho perto do formulário que o utiliza. Deixe o pai responsável pela lista e pela seleção da tarefa.

Escolha deliberadamente quando descartar a edição: ao fechar, ao trocar de tarefa ou em uma ação explícita. Para este fluxo, `useState`, eventos e identidade do componente são suficientes.

## Resumo e termos-chave

O editor mantém uma edição temporária. Salvar atualiza a lista; cancelar descarta o rascunho. Uma nova renderização preserva o estado enquanto a identidade do componente for mantida.

| Termo | Significado e uso |
|---|---|
| Rascunho | Estado temporário da edição. Permite cancelar sem modificar o registro salvo. |
| Montagem | Entrada de uma instância do componente na árvore. É quando seu estado é inicializado. |
| Desmontagem | Remoção da instância da árvore. Descarta seu estado local. |
| Identidade | Associação baseada no tipo, posição e chave do componente. Determina a preservação do estado. |
| `key` | Identificador que participa dessa associação. Usamos o ID da tarefa para distinguir os editores. |
