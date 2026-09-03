# Multi-Step Modal (Wizard): Controlling Steps with State

> **Section 3 · Chapter 6**

A **multi-step modal** — a wizard, checkout flow, or onboarding dialog — is one of the most common real-world UI patterns. It's also a perfect exercise: the "which step am I on" is just a piece of **state**, and everything else (which panel shows, whether Back/Next is enabled, progress) is **derived** from that state. This chapter pulls together state, conditional rendering, composition, and forms from the rest of Section 3.

## Concept

The whole pattern rests on one idea:

```jsx
const [step, setStep] = useState(0) // the current step index is state
```

Everything visible is computed from `step`:

- **Which panel renders** → conditional rendering keyed on `step`.
- **Back button** → disabled when `step === 0`.
- **Next vs Finish** → show "Finish" on the last step.
- **Progress bar** → `(step + 1) / totalSteps`.

Moving between steps is just updating that state — always with the **functional updater** and **clamping** so you never go out of bounds:

```jsx
const next = () => setStep((s) => Math.min(s + 1, steps.length - 1))
const back = () => setStep((s) => Math.max(s - 1, 0))
```

Two more pieces make it real:

1. **The modal itself** — an overlay you open/close with its own boolean state, closable via a button, backdrop click, and the `Escape` key.
2. **Form data across steps** — collect answers into one object as the user progresses, so the final step can submit everything.

## Run it

```bash
npm create vite@latest 20b-multi-step-modal -- --template react
cd 20b-multi-step-modal && npm install && npm run dev
```

We'll build a 3-step "Create account" wizard inside a modal:
1. Account (email)
2. Profile (name, role)
3. Review & submit

### The Modal shell

**`src/components/Modal.jsx`** — a reusable, accessible modal (complete the TODOs):

```jsx
import { useEffect } from 'react'

export default function Modal({ open, onClose, children }) {
  // close on Escape
  useEffect(() => {
    if (!open) return
    function onKey(e) {
      // TODO 1: if e.key === 'Escape', call onClose()
    }
    window.addEventListener('keydown', onKey)
    // TODO 2: return a cleanup that removes the listener
  }, [open, onClose])

  if (!open) return null // render nothing when closed

  return (
    <div
      onClick={onClose} // backdrop click closes
      style={{
        position: 'fixed', inset: 0, background: 'rgba(0,0,0,0.5)',
        display: 'grid', placeItems: 'center', zIndex: 50,
      }}
    >
      <div
        // TODO 3: stop clicks INSIDE the dialog from bubbling to the backdrop
        // onClick={(e) => e.stopPropagation()}
        role="dialog"
        aria-modal="true"
        style={{ background: '#fff', borderRadius: 12, padding: 24, width: 'min(420px, 90vw)' }}
      >
        {children}
      </div>
    </div>
  )
}
```

> The `stopPropagation` in TODO 3 is why clicking the backdrop closes the modal but clicking the form inside does not — a direct payoff from the [DOM & Event Listeners](JS-DOM-Event-Listeners) chapter on bubbling.

### The Wizard

**`src/components/Wizard.jsx`**:

```jsx
import { useState } from 'react'

const STEPS = ['Account', 'Profile', 'Review']

export default function Wizard({ onComplete }) {
  const [step, setStep] = useState(0)
  const [data, setData] = useState({ email: '', name: '', role: 'user' })

  const isFirst = step === 0
  const isLast = step === STEPS.length - 1

  // TODO 4: implement next() and back() with clamping (see the concept section)
  const next = () => {}
  const back = () => {}

  // update one field of the shared form object immutably
  const update = (e) => {
    const { name, value } = e.target
    setData((d) => ({ ...d, [name]: value }))
  }

  // TODO 5: simple per-step validation.
  // Step 0 requires a non-empty email containing '@'.
  // Step 1 requires a non-empty name. Otherwise allow proceeding.
  function canProceed() {
    // if (step === 0) return data.email.includes('@')
    // if (step === 1) return data.name.trim().length > 0
    return true
  }

  return (
    <div>
      {/* progress */}
      <p style={{ color: '#666', fontSize: 13 }}>
        Step {step + 1} of {STEPS.length} — {STEPS[step]}
      </p>
      <div style={{ height: 6, background: '#eee', borderRadius: 3, marginBottom: 16 }}>
        <div style={{
          height: '100%', borderRadius: 3, background: '#4f46e5',
          width: `${((step + 1) / STEPS.length) * 100}%`, transition: 'width .2s',
        }} />
      </div>

      {/* STEP PANELS — conditional rendering keyed on `step` */}
      {step === 0 && (
        <label>Email<br />
          <input name="email" value={data.email} onChange={update} placeholder="you@example.com" />
        </label>
      )}

      {step === 1 && (
        <>
          {/* TODO 6: a "name" text input and a "role" <select> (user/admin),
              both controlled by `data` and using `update` */}
        </>
      )}

      {step === 2 && (
        <div>
          <h4>Review</h4>
          {/* TODO 7: show a summary of data (email, name, role) */}
        </div>
      )}

      {/* NAVIGATION — buttons derived from state */}
      <div style={{ display: 'flex', justifyContent: 'space-between', marginTop: 20 }}>
        <button onClick={back} disabled={isFirst}>Back</button>
        {isLast ? (
          // TODO 8: on the last step, this button calls onComplete(data)
          <button onClick={() => {}}>Finish</button>
        ) : (
          <button onClick={next} disabled={!canProceed()}>Next</button>
        )}
      </div>
    </div>
  )
}
```

### Wiring it up

**`src/App.jsx`**:

```jsx
import { useState } from 'react'
import Modal from './components/Modal'
import Wizard from './components/Wizard'
import './App.css'

export default function App() {
  const [open, setOpen] = useState(false)
  const [result, setResult] = useState(null)

  function handleComplete(data) {
    // TODO 9: save the submitted data to `result`, then close the modal
    // setResult(data); setOpen(false)
  }

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Multi-step modal</h1>
      <button onClick={() => setOpen(true)}>Create account</button>

      {result && (
        <pre style={{ background: '#f5f5f5', padding: 12, marginTop: 16 }}>
          {JSON.stringify(result, null, 2)}
        </pre>
      )}

      <Modal open={open} onClose={() => setOpen(false)}>
        <Wizard onComplete={handleComplete} />
      </Modal>
    </main>
  )
}
```

## Your turn

1. Complete TODO 1–9.
2. Verify the flow:
   - Back is disabled on step 1; the last step shows **Finish** instead of Next.
   - Next is disabled until the current step's validation passes.
   - The progress bar fills as you advance.
   - Data entered on step 1 is still there if you go Back from step 2 (state persists).
   - Escape key and backdrop click close the modal; clicking inside the dialog does not.
   - Finishing shows the collected data as JSON and closes the modal.
3. Open the **⚛️ Components** tab, select `Wizard`, and watch `step` and `data` change as you navigate.
4. Commit:

```bash
git add 20b-multi-step-modal
git commit -m "feat(wizard): multi-step modal driven by state"
```

**Done looks like:** a modal wizard where a single `step` state controls which panel shows and the button behavior, form data survives back/forward navigation, and Finish emits the collected data.

## Why "derive from state" beats juggling flags

A tempting-but-worse approach is separate booleans: `showStep1`, `showStep2`, `isBackDisabled`… They drift out of sync fast. With **one** `step` number as the source of truth, every visual detail is *derived*, so it's impossible for the UI to contradict itself. This is the same single-source-of-truth principle from [Lifting State Up](Lifting-State-Up).

## Variations to try

- **Guard closing mid-flow:** ask "Discard progress?" before closing if `step > 0`.
- **URL-synced steps:** store the step in the URL (`?step=2`) so refresh/back-button work — a natural bridge to [Routing](Routing).
- **Reducer instead of two useStates:** move `step` + `data` into a single [useReducer](useReducer) with actions like `next`, `back`, `updateField`.
- **Extract a `useWizard` [custom hook](Custom-Hooks)** returning `{ step, next, back, isFirst, isLast }` so the pattern is reusable.
- **Validation library:** swap the hand-rolled `canProceed` for per-step schemas with [React Hook Form + Zod](Form-Libraries).

## Accessibility notes

- The dialog uses `role="dialog"` and `aria-modal="true"`. In production also **trap focus** inside the modal, move focus to it on open, restore focus to the trigger on close, and label it with `aria-labelledby`. Libraries in [UI Kits](UI-Kits) (Radix/shadcn, MUI, Chakra) handle this for you. Full WCAG compliance needs manual keyboard and screen-reader testing.

---

You finished the intermediate section! Next, build the everyday components from scratch: [Portals: Rendering Outside the Tree](Component-Portals) →
