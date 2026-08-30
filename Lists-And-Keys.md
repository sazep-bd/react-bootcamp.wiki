# Rendering Lists & Keys

> **Section 1 · Chapter 7**

To render a collection, you `map` an array to an array of JSX elements. React needs a **`key`** on each item so it can track which is which across renders.

## Concept

```jsx
const fruits = ['apple', 'pear', 'plum']

<ul>
  {fruits.map((fruit) => (
    <li key={fruit}>{fruit}</li>
  ))}
</ul>
```

Rules for keys:

- A key must be **unique among siblings** and **stable** (same item → same key over time).
- Prefer a real **id** (`item.id`). Only use the array index as a last resort — it breaks when items are reordered/inserted/removed.
- Keys are for React's bookkeeping; they are **not** passed to your component as a prop.

## Run it

```bash
npm create vite@latest 07-lists -- --template react
cd 07-lists && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState } from 'react'
import './App.css'

let nextId = 4

function App() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn JSX', done: true },
    { id: 2, text: 'Understand props', done: true },
    { id: 3, text: 'Master lists', done: false },
  ])
  const [text, setText] = useState('')

  function addTodo() {
    if (!text.trim()) return
    // TODO 1: add a new todo to the array (immutably!)
    // Hint: setTodos([...todos, { id: nextId++, text, done: false }])
    setText('')
  }

  function toggle(id) {
    // TODO 2: map over todos; for the matching id, return a copy with done flipped
    // setTodos(todos.map(t => t.id === id ? { ...t, done: !t.done } : t))
  }

  function remove(id) {
    // TODO 3: filter out the todo with this id
  }

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui', maxWidth: 400 }}>
      <h1>Todos</h1>
      <input value={text} onChange={(e) => setText(e.target.value)} placeholder="New todo" />
      <button onClick={addTodo}>Add</button>

      <ul>
        {/* TODO 4: map over todos. Each <li> needs key={todo.id}.
            Show the text (strike-through when done), a toggle checkbox, and a delete button. */}
      </ul>

      {/* TODO 5: show a count "X of Y done" below the list */}
    </main>
  )
}

export default App
```

## Your turn

1. Complete all TODOs, keeping every update **immutable** (spread/`map`/`filter`, never `push`/`splice`).
2. Ensure each `<li>` has a stable `key={todo.id}`. Add/remove items and confirm no key warnings in the console.
3. Commit.

**Done looks like:** you can add, toggle, and delete todos, with a live "done" count and no console warnings.

## Why not the index as key?

If you use `key={index}` and then delete the first item, every following item's index shifts. React thinks item content changed rather than that one was removed, which can misplace input focus and state. Use stable ids.

---

You finished the fundamentals! Next section: [useEffect: Side Effects](useEffect) →
