# Components

> **Section 1 · Chapter 2**

A **component** is a JavaScript function that returns JSX. Components are the building blocks of every React app — you compose small ones into bigger ones.

## Concept

```jsx
function Welcome() {
  return <h1>Welcome!</h1>
}
```

Rules:

1. **Name components with a Capital Letter.** `<Welcome />` is a component; `<welcome />` is treated as an HTML tag.
2. **A component returns JSX** (or `null`).
3. **Use it like a tag:** `<Welcome />`.
4. Keep components **small and focused** — one job each.

Composition — building a page from components:

```jsx
function Header() { return <header><h1>My Site</h1></header> }
function Footer() { return <footer>© 2025</footer> }

function App() {
  return (
    <>
      <Header />
      <main>Content</main>
      <Footer />
    </>
  )
}
```

## Run it

```bash
npm create vite@latest 02-components -- --template react
cd 02-components && npm install && npm run dev
```

Create `src/components/` and split the UI into files.

**`src/components/Header.jsx`** (complete the TODOs):

```jsx
export default function Header() {
  return (
    <header style={{ borderBottom: '1px solid #ccc', paddingBottom: '1rem' }}>
      {/* TODO 1: render a site title in an <h1> */}
    </header>
  )
}
```

**`src/components/Card.jsx`**:

```jsx
export default function Card() {
  // TODO 2: return a <div> with a heading and a paragraph describing anything you like
  return null
}
```

**`src/App.jsx`**:

```jsx
import Header from './components/Header'
import Card from './components/Card'
import './App.css'

function App() {
  return (
    <div style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <Header />
      {/* TODO 3: render three <Card /> components */}
      {/* TODO 4: add a <Footer /> component (create the file yourself) */}
    </div>
  )
}

export default App
```

## Your turn

1. Finish TODO 1–4 (including creating `Footer.jsx`).
2. Open the **⚛️ Components** tab and confirm the tree shows `App → Header, Card, Card, Card, Footer`.
3. Commit.

**Done looks like:** a page with a header, three cards, and a footer, each in its own file.

## Why split into files?

- Reuse (`<Card />` three times).
- Readability — each file does one thing.
- Easier testing later.

---

Next: [Props: Passing Data Down](Props) →
