# Conditional Rendering

> **Section 1 · Chapter 6**

Often you want to show something only when a condition is true — a spinner while loading, an error message on failure, a logged-in menu. React uses plain JavaScript for this.

## Concept

Three common patterns:

```jsx
// 1. Ternary — choose between two things
{isLoggedIn ? <Dashboard /> : <Login />}

// 2. Logical AND — render or nothing
{hasError && <p className="error">Something broke</p>}

// 3. Early return / variable — for bigger branches
function Status({ state }) {
  if (state === 'loading') return <Spinner />
  if (state === 'error') return <Error />
  return <Data />
}
```

Remember from the JSX chapter: `false`, `null`, and `undefined` render nothing. That's what makes `{cond && <X/>}` work.

> Watch out: `{count && <p>...</p>}` renders `0` when count is `0` (because `0` is falsy but *renders*). Use `{count > 0 && ...}` instead.

## Run it

```bash
npm create vite@latest 06-conditional -- --template react
cd 06-conditional && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState } from 'react'
import './App.css'

function App() {
  const [status, setStatus] = useState('idle') // idle | loading | success | error
  const [count, setCount] = useState(0)

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <div>
        {['idle', 'loading', 'success', 'error'].map((s) => (
          <button key={s} onClick={() => setStatus(s)}>{s}</button>
        ))}
      </div>

      <section style={{ marginTop: 16 }}>
        {/* TODO 1: if status === 'loading', render <p>Loading…</p> using && */}

        {/* TODO 2: if status === 'error', render a red <p>Error!</p> */}

        {/* TODO 3: use a ternary — if status === 'success' show "Done ✅",
            otherwise show "Waiting…" */}
      </section>

      <section style={{ marginTop: 16 }}>
        <button onClick={() => setCount((c) => c + 1)}>Add item</button>
        {/* TODO 4: show "Cart is empty" when count === 0,
            else show "{count} items". Avoid the 0-rendering gotcha! */}
      </section>
    </main>
  )
}

export default App
```

## Your turn

1. Complete all TODOs. Click each status button and confirm the right message appears.
2. Verify the cart shows "Cart is empty" at 0 (not the number `0`).
3. Commit.

**Done looks like:** the message region reacts to the status buttons, and the cart text switches correctly at zero.

## Choosing a pattern

- Two options → **ternary**.
- One option or nothing → **`&&`**.
- Several branches or big blocks → **early `return`** / a helper variable.

---

Next: [Rendering Lists & Keys](Lists-And-Keys) →
