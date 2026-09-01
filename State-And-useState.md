# State & the useState Hook

> **Section 1 · Chapter 5**

**State** is data that changes over time and, when it changes, causes the component to **re-render**. Props come from the parent; state is owned and updated by the component itself. You create state with the **`useState`** hook.

## Concept

```jsx
import { useState } from 'react'

function Counter() {
  const [count, setCount] = useState(0) // [value, setter], initial 0

  return <button onClick={() => setCount(count + 1)}>Clicked {count} times</button>
}
```

- `useState(initial)` returns a **pair**: the current value and a setter function.
- Call the **setter** to update — never assign `count = 5` directly. React won't notice direct assignment.
- Setting state **schedules a re-render**; the new value shows on the next render.
- Updates can be **functional** when the new value depends on the old: `setCount(c => c + 1)` — safer for rapid updates.

**Rules of hooks:** call hooks at the **top level** of a component (not inside loops, conditions, or nested functions), and only from React components or custom hooks.

## Run it

```bash
npm create vite@latest 04-state -- --template react
cd 04-state && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [count, setCount] = useState(0)
  // TODO 1: add a boolean state "isOn", initial false
  // const [isOn, setIsOn] = useState(...)

  // TODO 2: add a string state "name", initial '' (empty)

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <section>
        <h2>Counter</h2>
        <button onClick={() => setCount(count + 1)}>+1</button>
        {/* TODO 3: add a -1 button using the FUNCTIONAL updater: setCount(c => c - 1) */}
        {/* TODO 4: add a Reset button that sets count back to 0 */}
        <p>Count: {count}</p>
      </section>

      <section>
        <h2>Toggle</h2>
        {/* TODO 5: a button that flips isOn (setIsOn(v => !v)), showing "ON"/"OFF" */}
      </section>

      <section>
        <h2>Live input</h2>
        {/* TODO 6: an <input> whose value is `name` and onChange calls setName(e.target.value) */}
        {/* TODO 7: below it, show "Hello, {name}" */}
      </section>
    </main>
  )
}

export default App
```

## Your turn

1. Complete all TODOs.
2. Open **⚛️ Components**, select `App`, and watch the **hooks** values change as you interact.
3. Rapidly click `+1` several times — since we use the functional updater where needed, no updates are lost.
4. Commit.

**Done looks like:** a working counter (+1/−1/reset), a toggle button, and an input that live-greets you.

## Mental model

> A component is a function of its **props** and **state**. When either changes, React calls your function again and updates the screen to match what you returned.

## Gotchas

- State updates are **asynchronous/batched** — reading `count` right after `setCount` still shows the old value in that same function.
- Never mutate state objects/arrays directly. Create a new one: `setItems([...items, newItem])`.

---

Next: [Handling Events](Handling-Events) →
