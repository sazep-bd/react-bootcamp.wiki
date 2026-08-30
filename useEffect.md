# useEffect: Side Effects

> **Section 2 · Chapter 1**

Rendering should be **pure** — given the same props/state, return the same JSX with no side effects. But real apps need side effects: fetching data, subscriptions, timers, reading/writing the DOM or `localStorage`. **`useEffect`** runs code *after* render, at the right time.

## Concept

```jsx
import { useEffect } from 'react'

useEffect(() => {
  // effect: runs after render
  return () => {
    // cleanup: runs before the next effect and on unmount
  }
}, [dependencies])
```

The **dependency array** controls when the effect re-runs:

| Dependencies | Runs… |
|--------------|-------|
| `[]` | once, after the first render (mount) |
| `[a, b]` | after mount, and whenever `a` or `b` change |
| *(omitted)* | after **every** render (rarely what you want) |

The **cleanup function** is critical for subscriptions/timers — it prevents leaks and duplicate work.

> In development, React StrictMode intentionally mounts, unmounts, and remounts components once, so effects run twice. Correct cleanup makes this harmless. Don't "fix" it by removing StrictMode.

## Run it

```bash
npm create vite@latest 10-useeffect -- --template react
cd 10-useeffect && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState, useEffect } from 'react'
import './App.css'

function App() {
  const [count, setCount] = useState(0)
  const [seconds, setSeconds] = useState(0)

  // TODO 1: sync the document title with count.
  // Effect body: document.title = `Count: ${count}`
  // Dependencies: [count]

  // TODO 2: start an interval that increments `seconds` every 1000ms.
  // IMPORTANT: return a cleanup that calls clearInterval(id).
  // Dependencies: [] so it starts once.
  useEffect(() => {
    // const id = setInterval(() => setSeconds(s => s + 1), 1000)
    // return () => clearInterval(id)
  }, [])

  // TODO 3: log 'App mounted' once on mount ([] deps),
  // and return a cleanup that logs 'App unmounted'.

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <p>Timer: {seconds}s (check that it doesn't speed up or leak)</p>
      <button onClick={() => setCount((c) => c + 1)}>Count: {count}</button>
      <p>Look at the browser tab title 👆</p>
    </main>
  )
}

export default App
```

## Your turn

1. Complete all TODOs.
2. Confirm the **tab title** changes with the count (TODO 1).
3. Confirm the timer increments **once per second** and doesn't accelerate — proof your cleanup works.
4. Commit.

**Done looks like:** the tab title tracks the count, and a leak-free 1-second timer runs.

## Common mistakes

- **Missing cleanup** for timers/subscriptions → leaks and duplicate intervals.
- **Wrong dependencies** → stale values or infinite loops. Include every reactive value the effect reads.
- **Setting state unconditionally inside an effect that depends on that state** → infinite re-render loop.
- Prefer *not* using effects for things you can compute during render or handle in an event handler. Effects are for synchronizing with **external** systems.

---

Next: [useRef: Escaping the Render](useRef) →
