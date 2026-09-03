# Portals: Rendering Outside the Tree

> **Section 3.5 · Chapter 1**

Some components — modals, tooltips, dropdowns, toasts — need to render *visually* on top of everything, but *logically* they belong deep inside your component tree. If you render them where they live, parent `overflow: hidden`, `z-index`, or `transform` can clip or trap them. **Portals** solve this: they let you render a component's output into a **different DOM node** while keeping it in the React tree where you wrote it.

This is the primitive that the next chapters (dropdown, toast) and the earlier [Modal](Multi-Step-Modal) build on.

## Concept

```jsx
import { createPortal } from 'react-dom'

function Modal({ children }) {
  return createPortal(
    children,                       // what to render
    document.getElementById('modal-root') // WHERE in the DOM to render it
  )
}
```

Key points:

- The portal's children render into the **target DOM node**, not the parent component's DOM position.
- But in React terms they're still children — **context, props, and event bubbling work as if they were in the tree**. A click inside a portal still bubbles to the React parent that rendered it, even though it's elsewhere in the DOM.
- You need a target node in the DOM. Add one to `index.html`, or create/append it at runtime.

## Run it

```bash
npm create vite@latest 30-portals -- --template react
cd 30-portals && npm install && npm run dev
```

Add a portal target to `index.html`, right after `<div id="root">`:

```html
<div id="root"></div>
<div id="portal-root"></div>  <!-- TODO 1: add this line -->
```

**`src/components/Portal.jsx`** — a reusable portal wrapper (complete TODOs):

```jsx
import { createPortal } from 'react-dom'

export default function Portal({ children }) {
  const target = document.getElementById('portal-root')
  if (!target) return null
  // TODO 2: return createPortal(children, target)
  return null
}
```

**`src/App.jsx`** — prove the clipping problem, then fix it with the portal:

```jsx
import { useState } from 'react'
import Portal from './components/Portal'
import './App.css'

export default function App() {
  const [open, setOpen] = useState(false)

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Portals</h1>

      {/* This container CLIPS its children. A popup rendered inside it gets cut off. */}
      <div style={{ overflow: 'hidden', height: 80, border: '2px dashed #f00', padding: 8 }}>
        clipping box (overflow: hidden)
        <button onClick={() => setOpen((o) => !o)}>Toggle popup</button>

        {/* TODO 3: FIRST render this popup WITHOUT the portal and watch it get clipped
            by the red box. Then wrap it in <Portal>...</Portal> and see it escape. */}
        {open && (
          <div style={{
            position: 'fixed', top: 100, left: 100, padding: 16,
            background: '#4f46e5', color: '#fff', borderRadius: 8,
          }}>
            I render into #portal-root, so the red box can't clip me.
            {/* clicks here still bubble to App — portals keep React tree semantics */}
          </div>
        )}
      </div>
    </main>
  )
}
```

## Your turn

1. Complete TODO 1–3.
2. First render the popup **without** `<Portal>` — confirm the red `overflow: hidden` box clips it.
3. Wrap it in `<Portal>` — confirm it now escapes the box (inspect the **Elements** tab: the popup lives under `#portal-root`, not inside the red box).
4. Add a `console.log` in an `onClick` on the popup and confirm the click still bubbles to a handler on `App` — proof that React tree semantics survive the portal.
5. Commit:

```bash
git add 30-portals index.html
git commit -m "feat(portals): render outside the DOM tree with createPortal"
```

**Done looks like:** the popup visually escapes a clipping container while still behaving like a child of `App` in React.

## When you'll use this

- **Modals / dialogs** — full-screen overlays (see [Multi-Step Modal](Multi-Step-Modal)).
- **Dropdowns / popovers** — so menus aren't clipped by scroll containers ([next chapters](Component-Dropdown)).
- **Toasts** — a fixed notification layer ([Toast chapter](Component-Toast)).
- **Tooltips** — positioned relative to a trigger without layout interference.

UI kits ([UI Kits](UI-Kits)) portal these components for you, but knowing the primitive means you can build or debug them yourself.

---

Next: [Tabs](Component-Tabs) →
