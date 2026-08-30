# Component Composition

> **Section 3 · Chapter 2**

**Composition** is React's answer to reuse and flexibility: instead of inheritance, you build complex UIs by combining components and passing JSX **through** them via `children` and named props ("slots").

## Concept

The `children` prop — content nested between a component's tags:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>
}
<Card><h2>Title</h2><p>Body</p></Card>
```

**Slots** — accept JSX as named props for multiple regions:

```jsx
function Layout({ header, sidebar, content }) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{content}</main>
    </div>
  )
}
<Layout header={<Nav />} sidebar={<Menu />} content={<Page />} />
```

This keeps components generic (a `Card` doesn't care what's inside) and avoids deep, rigid prop chains.

## Run it

```bash
npm create vite@latest 17-composition -- --template react
cd 17-composition && npm install && npm run dev
```

**`src/components/Card.jsx`** (complete TODOs):

```jsx
export default function Card({ title, children, footer }) {
  return (
    <div style={{ border: '1px solid #ddd', borderRadius: 8, padding: 16, marginBottom: 12 }}>
      {/* TODO 1: render `title` in an <h3> only if it exists */}
      {/* TODO 2: render `children` as the body */}
      {/* TODO 3: render `footer` in a <div> only if it exists */}
    </div>
  )
}
```

**`src/components/Split.jsx`** — a slot-based layout:

```jsx
export default function Split({ left, right }) {
  // TODO 4: render left and right side by side (flex, gap 16)
  return null
}
```

**`src/App.jsx`**:

```jsx
import Card from './components/Card'
import Split from './components/Split'
import './App.css'

export default function App() {
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      {/* TODO 5: use <Split> with a <Card> on each side.
          Put arbitrary children and a footer button in at least one card. */}
    </main>
  )
}
```

## Your turn

1. Complete all TODOs. Note how `Card` works with *any* children without changing its code.
2. Put different content in each card to prove the component is generic.
3. Commit.

**Done looks like:** a two-column layout of reusable cards, each with a title, arbitrary body, and optional footer.

## Composition vs configuration

Prefer passing **JSX** (composition) over piling up boolean/string props to control rendering. It scales better: a `Card` that accepts `children` never needs a new prop for every possible layout.

---

Next: [Lifting State Up](Lifting-State-Up) →
