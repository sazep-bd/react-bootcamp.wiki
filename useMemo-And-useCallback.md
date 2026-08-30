# useMemo & useCallback

> **Section 2 · Chapter 5**

These two hooks are about **memoization** — caching a value or a function between renders so you don't recompute or recreate it unnecessarily. They're optimization tools; reach for them when you have a measured performance problem, not by default.

## Concept

**`useMemo`** caches a computed **value**:

```jsx
const expensive = useMemo(() => slowCompute(a, b), [a, b])
// recomputes only when a or b change
```

**`useCallback`** caches a **function** identity:

```jsx
const handleClick = useCallback(() => doThing(id), [id])
// same function reference across renders unless id changes
```

`useCallback(fn, deps)` is just `useMemo(() => fn, deps)`.

Why function identity matters: passing a fresh function to a `React.memo` child on every render defeats the memoization, because the prop "changed." A stable `useCallback` reference lets the child skip re-rendering.

> Don't sprinkle these everywhere. Memoization has its own cost. Measure with the **Profiler** first (see [DevTools](Browser-And-React-DevTools) and [Performance](Performance)).

## Run it

```bash
npm create vite@latest 14-memo -- --template react
cd 14-memo && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState, useMemo, useCallback, memo } from 'react'
import './App.css'

// a child that logs when it renders
const Child = memo(function Child({ onAction, label }) {
  console.log('Child rendered:', label)
  return <button onClick={onAction}>{label}</button>
})

function slowSum(n) {
  console.log('computing slowSum...')
  let total = 0
  for (let i = 0; i < n * 1_000_000; i++) total += i
  return total
}

export default function App() {
  const [count, setCount] = useState(1)
  const [other, setOther] = useState(0)

  // TODO 1: memoize slowSum(count) so it only recomputes when `count` changes.
  // const total = useMemo(() => slowSum(count), [count])
  const total = slowSum(count) // <-- currently recomputes every render; fix with useMemo

  // TODO 2: wrap this handler in useCallback with [] deps so its identity is stable,
  // letting the memoized Child skip re-rendering when only `other` changes.
  const handleAction = () => setCount((c) => c + 1)

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <p>count: {count} · slowSum: {total}</p>
      <p>other: {other}</p>
      <button onClick={() => setOther((o) => o + 1)}>Change unrelated state</button>
      <Child onAction={handleAction} label="Increment count" />
    </main>
  )
}
```

## Your turn

1. Open the **Console**. Click "Change unrelated state" a few times **before** fixing anything — note `computing slowSum...` and `Child rendered` log every time (wasteful).
2. Complete TODO 1 (`useMemo`) and TODO 2 (`useCallback`).
3. Click "Change unrelated state" again — `slowSum` should no longer recompute, and `Child` should no longer re-render.
4. Commit.

**Done looks like:** changing unrelated state no longer triggers the slow computation or the child re-render.

## Rules of thumb

- Optimize **after** measuring, not before.
- `useMemo` for expensive calculations or stable object/array props.
- `useCallback` for functions passed to memoized children or to effect dependency arrays.
- The dependency array must list everything the memoized code reads.

---

Next: [Custom Hooks](Custom-Hooks) →
