# Global State: Redux Toolkit vs Zustand vs Jotai

> **Section 4 · Chapter 3**

When many unrelated parts of the app need the same **client** state (auth, cart, theme, UI toggles) and `useContext` gets unwieldy, reach for a global state library. Remember: **server data** belongs in a query library (previous chapter), not here.

## The contenders

| | **Redux Toolkit (RTK)** | **Zustand** | **Jotai** |
|--|------------------------|-------------|-----------|
| Model | Single store, reducers, actions | Single store, hook-based | Atoms (bottom-up) |
| Boilerplate | Most (but structured) | Minimal | Minimal |
| Bundle size | Largest | Very small | Very small |
| DevTools | Excellent, time-travel | Good | Good |
| Best when… | Large apps needing structure & tooling | Most apps; simple + fast | Fine-grained, atom-level reactivity |

In 2026 the ecosystem has largely converged on a mental model: local state in components, global client state in **Zustand** or **Redux Toolkit**, server state in TanStack Query. Zustand's download numbers have overtaken Redux Toolkit's, largely due to its minimal API. _Rephrased for compliance with licensing restrictions._ Sources: [Redux Toolkit ↗](https://redux-toolkit.js.org), [Zustand ↗](https://zustand.docs.pmnd.rs), [Jotai ↗](https://jotai.org).

We'll build the same counter + todo store in each.

## Run it

```bash
npm create vite@latest 23-state-management -- --template react
cd 23-state-management && npm install && npm run dev
```

---

## Option A — Zustand (start here)

```bash
npm install zustand
```

**`src/store.js`** (complete TODOs):

```js
import { create } from 'zustand'

export const useStore = create((set) => ({
  count: 0,
  todos: [],
  // TODO 1: increment: () => set(state => ({ count: state.count + 1 }))
  // TODO 2: addTodo: (text) => set(state => ({ todos: [...state.todos, text] }))
}))
```

**`src/App.jsx`**:

```jsx
import { useStore } from './store'

export default function App() {
  // select only what you need — components re-render only when that slice changes
  const count = useStore((s) => s.count)
  const increment = useStore((s) => s.increment)
  // TODO 3: read todos and addTodo from the store

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <button onClick={increment}>count: {count}</button>
      {/* TODO 4: an input + button to addTodo, and a list of todos */}
    </main>
  )
}
```

No provider needed — that's a Zustand hallmark.

---

## Option B — Redux Toolkit

```bash
npm install @reduxjs/toolkit react-redux
```

**`src/store.js`**:

```js
import { configureStore, createSlice } from '@reduxjs/toolkit'

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    // TODO 5: increment(state) { state.value += 1 }  // RTK uses Immer, so "mutating" is safe here
  },
})

export const { increment } = counterSlice.actions
export const store = configureStore({ reducer: { counter: counterSlice.reducer } })
```

Wrap the app in `<Provider store={store}>` (in `main.jsx`), then in a component:

```jsx
import { useSelector, useDispatch } from 'react-redux'
import { increment } from './store'

const count = useSelector((s) => s.counter.value)
const dispatch = useDispatch()
<button onClick={() => dispatch(increment())}>count: {count}</button>
```

Install the **Redux DevTools** browser extension to see actions and time-travel.

---

## Option C — Jotai (atomic)

```bash
npm install jotai
```

```jsx
import { atom, useAtom } from 'jotai'

const countAtom = atom(0)

function Counter() {
  const [count, setCount] = useAtom(countAtom)
  return <button onClick={() => setCount((c) => c + 1)}>count: {count}</button>
}
```

Atoms are tiny, independent pieces of state; components subscribe only to the atoms they read.

## Your turn

1. Complete Option A (Zustand) fully — counter and todos work with no provider.
2. Complete Option B's `increment` reducer and wire the counter with `useSelector`/`useDispatch`. Open Redux DevTools and watch the action fire.
3. Try Option C's atom counter.
4. Commit.

**Done looks like:** the same feature implemented three ways; you can articulate the tradeoffs.

## Recommendation

Default to **Zustand** for most apps (minimal, fast). Choose **Redux Toolkit** for large apps that benefit from strict structure and its tooling. Consider **Jotai** when you want fine-grained atomic reactivity. And don't put server data in any of them — that's TanStack Query's job.

---

Next: [Styling: Tailwind vs CSS Modules vs styled-components](Styling) →
