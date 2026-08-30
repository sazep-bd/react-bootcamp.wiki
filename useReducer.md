# useReducer: Structured State

> **Section 2 · Chapter 4**

When state updates get complex — multiple related fields, or the next state depends on the action taken — **`useReducer`** organizes updates into a single function. If you've seen Redux, this is the same idea, built into React.

## Concept

```jsx
import { useReducer } from 'react'

function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 }
    case 'reset': return { count: 0 }
    default: return state
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 })
// trigger an update:
dispatch({ type: 'increment' })
```

- A **reducer** is a pure function `(state, action) => newState`.
- You **dispatch** actions (plain objects, by convention `{ type, ...payload }`).
- All the update logic lives in one place — easier to test and reason about than scattered `setState` calls.

`useState` vs `useReducer`: reach for the reducer when several values change together, when the next state depends on the previous in nontrivial ways, or when you want update logic centralized.

## Run it

```bash
npm create vite@latest 13-usereducer -- --template react
cd 13-usereducer && npm install && npm run dev
```

Replace `src/App.jsx` — build a todo reducer:

```jsx
import { useReducer, useState } from 'react'
import './App.css'

let nextId = 1

const initialState = { todos: [] }

function reducer(state, action) {
  switch (action.type) {
    case 'added':
      // TODO 1: return state with a new todo appended
      // { ...state, todos: [...state.todos, { id: nextId++, text: action.text, done: false }] }
      return state
    case 'toggled':
      // TODO 2: flip done for the todo whose id === action.id
      return state
    case 'deleted':
      // TODO 3: remove the todo whose id === action.id
      return state
    case 'clearedCompleted':
      // TODO 4: keep only todos where done === false
      return state
    default:
      return state
  }
}

export default function App() {
  const [state, dispatch] = useReducer(reducer, initialState)
  const [text, setText] = useState('')

  function add() {
    if (!text.trim()) return
    dispatch({ type: 'added', text })
    setText('')
  }

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui', maxWidth: 420 }}>
      <h1>Reducer Todos</h1>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button onClick={add}>Add</button>
      <button onClick={() => dispatch({ type: 'clearedCompleted' })}>Clear completed</button>

      <ul>
        {state.todos.map((t) => (
          <li key={t.id}>
            <input type="checkbox" checked={t.done} onChange={() => dispatch({ type: 'toggled', id: t.id })} />
            <span style={{ textDecoration: t.done ? 'line-through' : 'none' }}>{t.text}</span>
            <button onClick={() => dispatch({ type: 'deleted', id: t.id })}>✕</button>
          </li>
        ))}
      </ul>
    </main>
  )
}
```

## Your turn

1. Implement all four reducer cases (keep them **pure** and **immutable**).
2. Add, toggle, delete, and clear completed. Confirm the reducer is the single source of update logic.
3. Commit.

**Done looks like:** a fully working todo app where every change flows through `dispatch` → `reducer`.

## Gotchas

- Reducers must be **pure**: no fetching, no mutation, no `Date.now()` deciding output. Compute new state only from `state` + `action`.
- Always handle the `default` case by returning `state` unchanged.

---

Next: [useMemo & useCallback](useMemo-And-useCallback) →
