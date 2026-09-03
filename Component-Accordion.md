# Accordion: Expand / Collapse Panels

> **Section 3.5 · Chapter 3**

An accordion is a list of sections that expand and collapse. It's a small but rich exercise: you choose between **single-open** (only one panel at a time) and **multi-open** (any number open), and both are just different shapes of state.

## Concept

- **Multi-open:** track a **set** of open indices. Toggling adds/removes from the set.
- **Single-open:** track **one** open index (or `null`). Toggling either opens a panel or closes it if it's already open.

```jsx
// multi-open: a Set of open ids
const [open, setOpen] = useState(new Set())
// single-open: one id or null
const [openId, setOpenId] = useState(null)
```

Each panel's visibility is derived from that state — same [conditional rendering](Conditional-Rendering) idea again.

## Run it

```bash
npm create vite@latest 32-accordion -- --template react
cd 32-accordion && npm install && npm run dev
```

**`src/components/Accordion.jsx`** (complete TODOs):

```jsx
import { useState } from 'react'

const ITEMS = [
  { id: 'shipping', title: 'Shipping', body: 'We ship worldwide in 3–5 days.' },
  { id: 'returns', title: 'Returns', body: '30-day return policy, no questions asked.' },
  { id: 'support', title: 'Support', body: 'Email us any time at help@example.com.' },
]

export default function Accordion({ allowMultiple = false }) {
  // single-open uses one id; multi-open uses a Set. We keep a Set and cap it to 1 when !allowMultiple.
  const [open, setOpen] = useState(() => new Set())

  function toggle(id) {
    setOpen((prev) => {
      const next = new Set(prev) // immutable: copy before mutating
      if (next.has(id)) {
        // TODO 1: it's open -> close it (next.delete(id))
      } else {
        // TODO 2: it's closed -> open it. If !allowMultiple, clear others first.
        // if (!allowMultiple) next.clear()
        // next.add(id)
      }
      return next
    })
  }

  return (
    <div style={{ border: '1px solid #ddd', borderRadius: 8, overflow: 'hidden', maxWidth: 420 }}>
      {ITEMS.map((item) => {
        const isOpen = open.has(item.id)
        return (
          <div key={item.id} style={{ borderBottom: '1px solid #eee' }}>
            <button
              onClick={() => toggle(item.id)}
              aria-expanded={isOpen}
              style={{ width: '100%', textAlign: 'left', padding: 12, background: '#fafafa', border: 'none', cursor: 'pointer', display: 'flex', justifyContent: 'space-between' }}
            >
              <span>{item.title}</span>
              <span>{isOpen ? '−' : '+'}</span>
            </button>
            {/* TODO 3: render the body in a <div> only when isOpen */}
          </div>
        )
      })}
    </div>
  )
}
```

**`src/App.jsx`**:

```jsx
import { useState } from 'react'
import Accordion from './components/Accordion'
import './App.css'

export default function App() {
  const [multi, setMulti] = useState(false)
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Accordion</h1>
      <label>
        <input type="checkbox" checked={multi} onChange={(e) => setMulti(e.target.checked)} /> allow multiple open
      </label>
      {/* remount when the mode changes so state resets cleanly */}
      <Accordion key={String(multi)} allowMultiple={multi} />
    </main>
  )
}
```

## Your turn

1. Complete TODO 1–3.
2. With "allow multiple" **off**, opening a panel closes the others. Turn it **on** and confirm several can be open at once.
3. Confirm clicking an open panel's header collapses it.
4. Commit.

**Done looks like:** an accordion that toggles panels, honoring single-open vs multi-open mode, with `aria-expanded` reflecting state.

## Note on the `Set` + immutability

We copy the `Set` (`new Set(prev)`) before changing it and return the copy. Mutating `prev` directly would keep the same reference and React might not re-render — the [immutability rule](DOM-And-Virtual-DOM) from the Virtual DOM chapter, applied to a `Set`.

## Related

- Toggling one-of-many is the same core idea as [Tabs](Component-Tabs); the difference is tabs force exactly one open, accordions allow zero-or-many.

---

Next: [Dropdown & Click-Outside](Component-Dropdown) →
