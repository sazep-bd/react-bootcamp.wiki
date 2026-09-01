# JSX: Describing UI

> **Section 1 · Chapter 1**

**JSX** is the syntax React uses to describe what the UI should look like. It looks like HTML inside JavaScript, but it's really JavaScript — it compiles to function calls that create elements.

## Concept

```jsx
const element = <h1>Hello</h1>
```

Rules that trip up beginners:

1. **Return one root element.** Wrap siblings in a parent or a **Fragment** `<>...</>`.
2. **Use `className`, not `class`** (`class` is a reserved word in JS).
3. **Embed JavaScript with `{ }`.** Anything inside `{}` is a JS expression.
4. **Attributes are camelCase:** `onClick`, `tabIndex`, `htmlFor`.
5. **Close every tag**, including `<img />` and `<br />`.

```jsx
const name = 'Ada'
const jsx = (
  <>
    <h1 className="title">Hello, {name}</h1>
    <p>{name.length} letters. 2 + 2 = {2 + 2}</p>
  </>
)
```

`{}` takes an **expression** (produces a value), not a statement. So `{a ? b : c}` works; `{if (a) {}}` does not.

## Run it

```bash
npm create vite@latest 01-jsx -- --template react
cd 01-jsx && npm install && npm run dev
```

Replace `src/App.jsx`:

```jsx
import './App.css'

function App() {
  const user = { name: 'CHANGE_ME', role: 'Student' }
  const today = new Date()

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      {/* TODO 1: render a heading that greets user.name */}

      {/* TODO 2: show user.role inside a <p> */}

      {/* TODO 3: render today's date. Hint: today.toLocaleDateString() */}

      {/* TODO 4: this <img> is broken JSX — fix it so it self-closes
          and uses the correct attribute name for alt text */}
      <img src="https://picsum.photos/200" alt="random">

      {/* TODO 5: use a Fragment <>...</> to render two <li> without an extra div */}
    </main>
  )
}

export default App
```

## Your turn

1. Complete all five TODOs. The page should have no console errors.
2. Confirm the broken `<img>` renders after you fix it.
3. Commit: `git commit -m "feat(jsx): complete jsx basics"`.

**Done looks like:** a greeting with your name, the role, today's date, an image, and a two-item list — all with a clean console.

## Gotchas

- `{}` renders values, but `false`, `null`, `undefined`, and `true` render *nothing* (useful for conditionals later).
- Comments inside JSX use `{/* ... */}`.
- Inline styles take an **object**: `style={{ color: 'red' }}` (double braces).

---

Next: [The DOM & the Virtual DOM](DOM-And-Virtual-DOM) →
