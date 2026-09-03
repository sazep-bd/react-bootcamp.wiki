# Dropdown & Click-Outside

> **Section 3.5 · Chapter 4**

A dropdown menu opens on click and — crucially — closes when you click **anywhere else** or press **Escape**. "Click outside to close" is a pattern you'll implement constantly, and it's the reason [`useRef`](useRef) and [event listeners](JS-DOM-Event-Listeners) matter. We'll extract the logic into a reusable [custom hook](Custom-Hooks).

## Concept

To detect a click outside an element:

1. Keep a **ref** on the dropdown's root DOM node.
2. Listen for `mousedown` on `document`.
3. If the click target is **not** inside the ref'd node, close.

```jsx
const ref = useRef(null)
useEffect(() => {
  function onDown(e) {
    if (ref.current && !ref.current.contains(e.target)) close()
  }
  document.addEventListener('mousedown', onDown)
  return () => document.removeEventListener('mousedown', onDown) // cleanup!
}, [])
```

`ref.current.contains(e.target)` is the key: it asks "is the clicked element inside my dropdown?"

## Run it

```bash
npm create vite@latest 33-dropdown -- --template react
cd 33-dropdown && npm install && npm run dev
```

**`src/hooks/useClickOutside.js`** — reusable hook (complete TODOs):

```js
import { useEffect } from 'react'

export function useClickOutside(ref, onOutside) {
  useEffect(() => {
    function handle(e) {
      // TODO 1: if ref.current exists AND does NOT contain e.target, call onOutside()
    }
    document.addEventListener('mousedown', handle)
    // TODO 2: return cleanup that removes the listener
  }, [ref, onOutside])
}
```

**`src/components/Dropdown.jsx`**:

```jsx
import { useState, useRef } from 'react'
import { useClickOutside } from '../hooks/useClickOutside'

const OPTIONS = ['Edit', 'Duplicate', 'Archive', 'Delete']

export default function Dropdown() {
  const [open, setOpen] = useState(false)
  const [selected, setSelected] = useState(null)
  const rootRef = useRef(null)

  // TODO 3: useClickOutside(rootRef, () => setOpen(false))

  function onKeyDown(e) {
    // TODO 4: if e.key === 'Escape', setOpen(false)
  }

  return (
    <div ref={rootRef} onKeyDown={onKeyDown} style={{ position: 'relative', display: 'inline-block' }}>
      <button onClick={() => setOpen((o) => !o)} aria-haspopup="menu" aria-expanded={open}>
        {selected ?? 'Actions'} ▾
      </button>

      {open && (
        <ul
          role="menu"
          style={{
            position: 'absolute', top: '100%', left: 0, margin: 4, padding: 4, listStyle: 'none',
            background: '#fff', border: '1px solid #ddd', borderRadius: 8, minWidth: 160,
            boxShadow: '0 4px 12px rgba(0,0,0,.1)',
          }}
        >
          {OPTIONS.map((opt) => (
            <li key={opt} role="menuitem">
              <button
                onClick={() => {
                  // TODO 5: set selected to opt and close the menu
                }}
                style={{ width: '100%', textAlign: 'left', border: 'none', background: 'none', padding: '8px 12px', cursor: 'pointer' }}
              >
                {opt}
              </button>
            </li>
          ))}
        </ul>
      )}
    </div>
  )
}
```

**`src/App.jsx`**:

```jsx
import Dropdown from './components/Dropdown'
import './App.css'

export default function App() {
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Dropdown</h1>
      <Dropdown />
      <p>Click the button, then click elsewhere or press Escape to close.</p>
    </main>
  )
}
```

## Your turn

1. Complete TODO 1–5.
2. Verify: clicking the button opens the menu; clicking **outside** closes it; clicking a menu item selects it and closes; **Escape** closes it.
3. Confirm there's no leaked listener — the cleanup in `useClickOutside` handles it (check that opening/closing repeatedly doesn't multiply handlers).
4. **Bonus:** add Arrow key navigation between menu items using refs or an active-index state.
5. Commit.

**Done looks like:** a menu that opens on click and reliably closes on outside-click, item-select, and Escape — with the outside-click logic living in a reusable hook.

## Why `mousedown`, not `click`?

Using `mousedown` closes the menu slightly earlier and avoids a subtle bug where a `click` that started inside but ended outside behaves oddly. It's the common choice for this pattern.

## Portal note

For dropdowns inside scrolling/overflow containers, render the menu through a [Portal](Component-Portals) so it isn't clipped. Position it relative to the trigger with `getBoundingClientRect()`. Libraries like Radix (used by [shadcn/ui](UI-Kits)) do exactly this.

## Related

- [useRef](useRef) for the DOM node reference, [Custom Hooks](Custom-Hooks) for reuse, [DOM & Event Listeners](JS-DOM-Event-Listeners) for `contains` and cleanup.

---

Next: [Toast Notifications](Component-Toast) →
