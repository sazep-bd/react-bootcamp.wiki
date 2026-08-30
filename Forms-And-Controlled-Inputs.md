# Forms & Controlled Inputs

> **Section 3 · Chapter 1**

Forms are where state and events meet. In React, the common approach is the **controlled input**: the input's value is driven by state, and every keystroke updates that state. React is the single source of truth.

## Concept

```jsx
const [email, setEmail] = useState('')
<input value={email} onChange={(e) => setEmail(e.target.value)} />
```

- **Controlled:** `value` comes from state; `onChange` updates it. You always know the current value.
- **Uncontrolled:** the DOM holds the value; you read it with a ref when needed (see [useRef](useRef)).

Multiple fields — keep them in one object and update by key:

```jsx
const [form, setForm] = useState({ name: '', email: '' })
function update(e) {
  const { name, value } = e.target
  setForm((f) => ({ ...f, [name]: value })) // computed key
}
<input name="email" value={form.email} onChange={update} />
```

Different input types:

- Text: `value` + `onChange`
- Checkbox: `checked` + `onChange` (read `e.target.checked`)
- Select: `value` on the `<select>` itself

## Run it

```bash
npm create vite@latest 16-forms -- --template react
cd 16-forms && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import { useState } from 'react'
import './App.css'

export default function App() {
  const [form, setForm] = useState({ name: '', email: '', plan: 'free', agree: false })
  const [errors, setErrors] = useState({})
  const [submitted, setSubmitted] = useState(null)

  function update(e) {
    const { name, value, type, checked } = e.target
    // TODO 1: update the matching field. For checkboxes use `checked`, otherwise `value`.
    // setForm(f => ({ ...f, [name]: type === 'checkbox' ? checked : value }))
  }

  function validate() {
    const next = {}
    // TODO 2: require name, require a valid-looking email (includes '@'),
    // and require agree === true. Fill `next` with messages.
    return next
  }

  function handleSubmit(e) {
    e.preventDefault()
    const next = validate()
    setErrors(next)
    // TODO 3: only if there are no errors, setSubmitted(form)
  }

  return (
    <form onSubmit={handleSubmit} style={{ padding: '2rem', fontFamily: 'system-ui', maxWidth: 360 }}>
      <label>Name<br /><input name="name" value={form.name} onChange={update} /></label>
      {errors.name && <p style={{ color: 'crimson' }}>{errors.name}</p>}

      <label>Email<br /><input name="email" value={form.email} onChange={update} /></label>
      {errors.email && <p style={{ color: 'crimson' }}>{errors.email}</p>}

      <label>Plan<br />
        <select name="plan" value={form.plan} onChange={update}>
          <option value="free">Free</option>
          <option value="pro">Pro</option>
        </select>
      </label>

      <label><input type="checkbox" name="agree" checked={form.agree} onChange={update} /> I agree</label>
      {errors.agree && <p style={{ color: 'crimson' }}>{errors.agree}</p>}

      <button type="submit">Sign up</button>

      {submitted && <pre>{JSON.stringify(submitted, null, 2)}</pre>}
    </form>
  )
}
```

## Your turn

1. Complete all TODOs so the form validates and, on success, shows the submitted JSON.
2. Try submitting empty — you should see field errors and no submission.
3. Commit.

**Done looks like:** a validated multi-field controlled form that echoes valid submissions as JSON.

## Note for later

This hand-rolled approach is great for learning. For big forms with complex validation you'll reach for a library — see [Form Libraries: React Hook Form vs Formik](Form-Libraries).

---

Next: [Component Composition](Component-Composition) →
