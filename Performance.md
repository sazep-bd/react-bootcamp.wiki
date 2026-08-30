# Performance & React.memo

> **Section 3 · Chapter 5**

React is fast by default, but as apps grow you can hit unnecessary re-renders. This chapter covers the core tools — `React.memo`, `useMemo`, `useCallback` — and, more importantly, **how to find** the problem before you fix it.

## Concept

A component re-renders when its **state** changes, its **parent** re-renders, or its **context** changes. Most re-renders are cheap. Problems appear when an expensive component re-renders needlessly.

**`React.memo`** skips re-rendering a component if its props are unchanged (shallow comparison):

```jsx
const Row = React.memo(function Row({ item }) { /* ... */ })
```

For `memo` to help, the props must actually be stable. That's where [`useCallback` and `useMemo`](useMemo-And-useCallback) come in — they keep function and object props referentially stable so `memo`'s shallow check passes.

**The workflow:**

1. **Measure** with the React DevTools **Profiler** (record → interact → stop).
2. Find components that re-render often or render slowly.
3. Apply the targeted fix (`memo` + stable props, or move state down, or split components).
4. **Re-measure** to confirm.

> Don't optimize blindly. Premature `memo`/`useMemo` everywhere adds complexity and can even hurt. Measure first.

## Run it

```bash
npm create vite@latest 21-performance -- --template react
cd 21-performance && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState, memo, useCallback } from 'react'
import './App.css'

// TODO 1: wrap this component in React.memo so it only re-renders when its props change.
// const ListItem = memo(function ListItem({ item, onSelect }) { ... })
function ListItem({ item, onSelect }) {
  console.log('render item', item.id) // watch this in the Console
  return <li onClick={() => onSelect(item.id)}>{item.label}</li>
}

const bigList = Array.from({ length: 200 }, (_, i) => ({ id: i, label: `Item ${i}` }))

export default function App() {
  const [selected, setSelected] = useState(null)
  const [text, setText] = useState('')

  // TODO 2: wrap onSelect in useCallback([]) so ListItem's memo isn't defeated
  const onSelect = (id) => setSelected(id)

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      {/* typing here should NOT re-render all 200 list items once memo + useCallback are in place */}
      <input value={text} onChange={(e) => setText(e.target.value)} placeholder="Type here" />
      <p>Selected: {selected ?? 'none'}</p>
      <ul>
        {bigList.map((item) => (
          <ListItem key={item.id} item={item} onSelect={onSelect} />
        ))}
      </ul>
    </main>
  )
}
```

## Your turn

1. **Before** any fix: open the Console and type in the input. Notice all 200 `render item` logs fire on every keystroke.
2. Apply TODO 1 (`memo`) and TODO 2 (`useCallback`).
3. Type again — the item logs should now be silent while typing.
4. Open the **Profiler**, record a keystroke, and confirm the list items no longer render.
5. Commit.

**Done looks like:** typing in the input no longer re-renders the 200 list items, confirmed in the Console and Profiler.

## A checklist for real apps

- Measure with the Profiler before optimizing.
- Keep state as **local** as possible; lifting state too high causes wide re-renders.
- Give lists **stable keys** (see [Lists & Keys](Lists-And-Keys)).
- Use `memo` + stable props for expensive, frequently-rendered children.
- Consider virtualization (e.g. `react-window`) for very long lists.

---

You finished the intermediate section! Next: [Routing: React Router vs TanStack Router](Routing) →
