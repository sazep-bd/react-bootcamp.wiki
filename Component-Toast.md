# Toast Notifications

> **Section 3.5 · Chapter 5**

A toast is a small, auto-dismissing notification ("Saved!", "Something went wrong"). It's the capstone of this section because it combines everything: a **queue in state**, a [**portal**](Component-Portals) for the fixed layer, **timers** with cleanup, and [**context**](useContext) so any component can trigger one with a simple `toast('message')`.

## Concept

The architecture most toast libraries use:

- A **provider** holds an array of active toasts in state and exposes an `addToast` function via context.
- Any component calls a `useToast()` hook to get `addToast` and fire a notification.
- The provider renders the toast list through a **portal** into a fixed-position container.
- Each toast **auto-removes** after a timeout; the timer is cleaned up if dismissed early.

```
useToast() → addToast(msg) → push to array state → render list in a portal → auto-remove after N ms
```

## Run it

```bash
npm create vite@latest 34-toast -- --template react
cd 34-toast && npm install && npm run dev
```

Add a portal target to `index.html`:

```html
<div id="root"></div>
<div id="toast-root"></div>  <!-- TODO 1: add this -->
```

**`src/toast/ToastContext.jsx`** (complete TODOs):

```jsx
import { createContext, useContext, useState, useCallback } from 'react'
import { createPortal } from 'react-dom'

const ToastContext = createContext(null)

let nextId = 1

export function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([])

  const removeToast = useCallback((id) => {
    // TODO 2: remove the toast with this id from state (filter)
  }, [])

  const addToast = useCallback((message, { type = 'info', duration = 3000 } = {}) => {
    const id = nextId++
    setToasts((list) => [...list, { id, message, type }])
    // TODO 3: after `duration` ms, call removeToast(id)
    // setTimeout(() => removeToast(id), duration)
  }, [removeToast])

  const target = document.getElementById('toast-root')

  return (
    <ToastContext.Provider value={{ addToast }}>
      {children}
      {target && createPortal(
        <div style={{ position: 'fixed', top: 16, right: 16, display: 'flex', flexDirection: 'column', gap: 8, zIndex: 100 }}>
          {toasts.map((t) => (
            <div
              key={t.id}
              onClick={() => removeToast(t.id)}
              role="status"
              style={{
                padding: '10px 14px', borderRadius: 8, color: '#fff', cursor: 'pointer', minWidth: 200,
                background: t.type === 'error' ? '#dc2626' : t.type === 'success' ? '#16a34a' : '#334155',
              }}
            >
              {t.message}
            </div>
          ))}
        </div>,
        target,
      )}
    </ToastContext.Provider>
  )
}

// TODO 4: export a custom hook useToast() that returns useContext(ToastContext).
// Throw a clear error if used outside the provider.
export function useToast() {
  // const ctx = useContext(ToastContext)
  // if (!ctx) throw new Error('useToast must be used within <ToastProvider>')
  // return ctx
}
```

**`src/App.jsx`**:

```jsx
import { ToastProvider, useToast } from './toast/ToastContext'
import './App.css'

function Demo() {
  const { addToast } = useToast()
  return (
    <div style={{ display: 'flex', gap: 8 }}>
      <button onClick={() => addToast('Saved!', { type: 'success' })}>Success</button>
      <button onClick={() => addToast('Something broke', { type: 'error' })}>Error</button>
      {/* TODO 5: a button that fires an info toast with a custom duration (e.g. 6000ms) */}
    </div>
  )
}

export default function App() {
  return (
    <ToastProvider>
      <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
        <h1>Toasts</h1>
        <Demo />
        <p>Fire several quickly — they stack and auto-dismiss.</p>
      </main>
    </ToastProvider>
  )
}
```

## Your turn

1. Complete TODO 1–5.
2. Fire several toasts quickly — confirm they **stack** and each **auto-dismisses** after its duration.
3. Click a toast to dismiss it early; confirm no error and no leftover timer misbehavior.
4. Confirm (Elements tab) the toasts render under `#toast-root`, not inside `Demo`.
5. Commit:

```bash
git add 34-toast index.html
git commit -m "feat(toast): context + portal + timer toast system"
```

**Done looks like:** any component can call `addToast(...)`; toasts stack in a fixed layer, auto-dismiss, and can be clicked away — all without prop drilling.

## Production considerations

- **Timer cleanup on early dismiss:** for correctness, store each toast's timer id and `clearTimeout` when removed early. Our version is simple (the callback just no-ops if the toast is already gone), which is fine for learning.
- **Animations:** add enter/exit transitions (CSS or a library).
- **Accessibility:** use an `aria-live` region so screen readers announce toasts; `role="status"` (polite) or `role="alert"` (assertive) depending on urgency. Full WCAG compliance requires manual screen-reader testing.
- In real projects, libraries like `react-hot-toast` or `sonner` give you this out of the box — but you now understand exactly what they do.

## Related

Pulls together [Portals](Component-Portals), [useContext](useContext), [Custom Hooks](Custom-Hooks), [useEffect](useEffect) timers, and immutable array updates from [Lists & Keys](Lists-And-Keys).

---

You can now build the everyday components from scratch. Next: [Routing: React Router vs TanStack Router](Routing) →
