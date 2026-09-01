# Handling Events

> **Section 1 · Chapter 6**

React attaches event handlers with camelCase props like `onClick`, `onChange`, `onSubmit`. You pass a **function** (not a call) as the handler.

## Concept

```jsx
<button onClick={handleClick}>Click</button>     // pass the function
<button onClick={() => doThing(id)}>Click</button> // wrap when you need arguments
```

- Pass `handleClick`, **not** `handleClick()` — the second one runs immediately during render.
- The handler receives a **synthetic event** `e` with the usual API: `e.target`, `e.preventDefault()`.
- For forms, call `e.preventDefault()` in `onSubmit` to stop a full page reload.

```jsx
function Form() {
  function handleSubmit(e) {
    e.preventDefault()      // stop the browser from reloading
    // ...read form values
  }
  return <form onSubmit={handleSubmit}><button>Go</button></form>
}
```

## Run it

```bash
npm create vite@latest 05-events -- --template react
cd 05-events && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [log, setLog] = useState([])
  const add = (msg) => setLog((l) => [msg, ...l])

  function handleClick() {
    // TODO 1: call add('button clicked')
  }

  // TODO 2: write handleMouseEnter that logs 'hovered'

  function handleKeyDown(e) {
    // TODO 3: log `key: ${e.key}` so you can see which key was pressed
  }

  function handleSubmit(e) {
    // TODO 4: prevent the default reload, then log 'form submitted'
  }

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <button onClick={handleClick}>Click me</button>{' '}
      {/* TODO 5: attach handleMouseEnter to this box with onMouseEnter */}
      <span style={{ padding: 8, background: '#eee' }}>Hover me</span>

      <form onSubmit={handleSubmit} style={{ marginTop: 16 }}>
        <input placeholder="Type & press keys" onKeyDown={handleKeyDown} />
        <button>Submit</button>
      </form>

      <h3>Event log</h3>
      <ul>{log.map((entry, i) => <li key={i}>{entry}</li>)}</ul>
    </main>
  )
}

export default App
```

## Your turn

1. Complete TODO 1–5. Every interaction should push a line into the log.
2. Confirm submitting the form does **not** reload the page (watch the tab spinner).
3. Commit.

**Done looks like:** clicking, hovering, key presses, and submitting all append entries to the visible log.

## Gotchas

- Passing arguments: use an arrow wrapper `onClick={() => remove(id)}`, otherwise it runs on render.
- `onChange` fires on every keystroke for inputs (not on blur like plain HTML).
- The event object is standard DOM-like; `e.currentTarget` is the element the handler is attached to.

---

Next: [Conditional Rendering](Conditional-Rendering) →
