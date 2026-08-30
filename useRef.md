# useRef: Escaping the Render

> **Section 2 · Chapter 2**

**`useRef`** gives you a mutable box (`ref.current`) that **persists across renders** but does **not** trigger a re-render when it changes. Two main uses: (1) referencing a DOM node, (2) storing a mutable value you don't want to render.

## Concept

```jsx
import { useRef } from 'react'

const inputRef = useRef(null)
// attach to a DOM node:
<input ref={inputRef} />
// later, imperatively:
inputRef.current.focus()
```

State vs ref:

| | `useState` | `useRef` |
|--|-----------|----------|
| Change triggers re-render? | ✅ yes | ❌ no |
| Good for UI values? | ✅ | ❌ |
| Good for DOM nodes / timers / previous values? | ❌ | ✅ |

Rule of thumb: if changing it should update the screen, use **state**. Otherwise consider a **ref**.

## Run it

```bash
npm create vite@latest 11-useref -- --template react
cd 11-useref && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useRef, useState, useEffect } from 'react'
import './App.css'

function App() {
  const inputRef = useRef(null)
  const renderCount = useRef(0)
  const [value, setValue] = useState('')

  // TODO 1: on mount, focus the input automatically.
  // useEffect(() => { inputRef.current.focus() }, [])

  // this increments on every render WITHOUT causing a render (that's the point)
  renderCount.current++

  function handleFocusClick() {
    // TODO 2: focus the input when this button is clicked (inputRef.current.focus())
  }

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <input ref={inputRef} value={value} onChange={(e) => setValue(e.target.value)} placeholder="I get focused" />
      <button onClick={handleFocusClick}>Focus the input</button>

      {/* TODO 3: show renderCount.current here. Type in the box and watch it climb —
          note the number updates on screen only because typing re-renders via state. */}
      <p>This component has rendered ??? times</p>
    </main>
  )
}

export default App
```

## Your turn

1. Complete the TODOs.
2. Confirm the input is focused on load (TODO 1).
3. Type a few characters and watch the render count rise. Notice: mutating `renderCount.current` alone never re-renders — it only *shows* because typing updates state.
4. Commit.

**Done looks like:** the input auto-focuses, the button re-focuses it, and the render counter reflects renders.

## Gotchas

- `ref.current` is `null` until the DOM node mounts — don't read it during the first render, read it in an effect or an event handler.
- Don't overuse refs to store UI data; that's what state is for. Refs are an escape hatch.

---

Next: [useContext: Avoiding Prop Drilling](useContext) →
