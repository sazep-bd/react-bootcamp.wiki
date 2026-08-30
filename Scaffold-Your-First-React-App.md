# Scaffold Your First React App (Vite)

> **Section 0 · Chapter 2**

We'll use **[Vite](https://vite.dev)** to create React apps. Vite is fast, is the current community default, and gives you a dev server with hot reloading so your changes show up instantly in the browser.

## Concept: what a React app actually is

A React app is just JavaScript that renders your UI into a single HTML element (usually `<div id="root">`). The pieces:

- `index.html` — the single page; contains `<div id="root">`.
- `src/main.jsx` — the **entry point**; mounts your app into `#root`.
- `src/App.jsx` — your **root component**.
- Vite — the tool that bundles it all and serves it during development.

## Run it

From the root of your `react-bootcamp` repo, create the first chapter folder using Vite's scaffolder:

```bash
# Pattern: npm create vite@latest <folder> -- --template react
npm create vite@latest 00-hello-react -- --template react

cd 00-hello-react
npm install
npm run dev
```

Open the URL it prints (usually `http://localhost:5173`). You should see the Vite + React starter page.

> Prefer TypeScript later? Use `--template react-ts`. We stick with plain `react` (JavaScript) for the fundamentals, then introduce TypeScript in Section 4.

## The entry point (read this)

`src/main.jsx` is where React attaches to the page:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import './index.css'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

`createRoot(...).render(<App />)` says: *render my `App` component into the `#root` div.*

## Boilerplate: make it yours

Replace the contents of `src/App.jsx` with this and finish the TODOs:

```jsx
import './App.css'

function App() {
  // TODO 1: change this to your own name
  const name = 'CHANGE_ME'

  return (
    <main style={{ fontFamily: 'system-ui', padding: '2rem' }}>
      <h1>Hello, {name} 👋</h1>

      {/* TODO 2: add a <p> that says which chapter you're on */}

      {/* TODO 3: add a button. We'll make it do something in the State chapter. */}
    </main>
  )
}

export default App
```

Save the file. The browser updates automatically — that's **Hot Module Replacement (HMR)**.

## Commit your work

```bash
git add 00-hello-react
git commit -m "feat(hello): scaffold first react app with vite"
```

> Vite already created a `.gitignore` inside `00-hello-react` that ignores its `node_modules/`. Good.

## Your turn

1. Complete TODO 1–3.
2. Confirm the page updates without a manual refresh when you save.
3. Commit.

**Done looks like:** the browser shows *"Hello, <your name>"*, a chapter line, and a button.

## Common issues

- **Blank page / errors:** open the browser console (next chapter) and read the first error.
- **Port in use:** Vite will offer a new port automatically; use the URL it prints.
- **`command not found: npm`:** install [Node.js](https://nodejs.org) 18+ and reopen the terminal.

---

Next: [The Browser DevTools & React DevTools](Browser-And-React-DevTools) →
