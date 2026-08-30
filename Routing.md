# Routing: React Router vs TanStack Router

> **Section 4 · Chapter 1**

Single-page apps need client-side routing: map the URL to which components render, without full page reloads. Two libraries dominate in 2026.

## The contenders

| | **React Router** (v7) | **TanStack Router** |
|--|----------------------|---------------------|
| Maturity | The long-time default, huge ecosystem | Newer, rising fast |
| Type safety | Good | Fully type-safe routes, params & search |
| Search params | `useSearchParams` | First-class, validated, typed |
| Mental model | Familiar, flexible | URL as typed state; compiler catches invalid links |
| Pick it when… | You want the well-trodden path and gradual adoption | You want end-to-end type safety and typed search params |

Content adapted from public comparisons; [React Router docs ↗](https://reactrouter.com) and [TanStack Router docs ↗](https://tanstack.com/router). _Rephrased for compliance with licensing restrictions._

Both are excellent. We'll build the same tiny app in each so you can compare.

## Run it

```bash
npm create vite@latest 20-routing -- --template react
cd 20-routing && npm install && npm run dev
```

---

## Option A — React Router

```bash
npm install react-router-dom
```

**`src/main.jsx`** — wrap the app in a router:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    {/* TODO 1: wrap <App /> in <BrowserRouter> */}
    <App />
  </StrictMode>,
)
```

**`src/App.jsx`**:

```jsx
import { Routes, Route, Link, useParams } from 'react-router-dom'

function Home() { return <h2>Home</h2> }
function About() { return <h2>About</h2> }
function User() {
  const { id } = useParams()
  // TODO 2: display the id from the URL, e.g. "User #id"
  return <h2>User</h2>
}
function NotFound() { return <h2>404</h2> }

export default function App() {
  return (
    <div style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <nav style={{ display: 'flex', gap: 12 }}>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
        <Link to="/users/42">User 42</Link>
      </nav>

      {/* TODO 3: add <Routes> with <Route> for "/", "/about",
          "/users/:id", and a catch-all path="*" -> NotFound */}
      <Routes>
        <Route path="/" element={<Home />} />
        {/* add the rest */}
      </Routes>
    </div>
  )
}
```

---

## Option B — TanStack Router (quick taste)

```bash
npm install @tanstack/react-router
```

TanStack defines routes as typed objects. A minimal shape:

```jsx
import { createRootRoute, createRoute, createRouter, RouterProvider, Link, Outlet } from '@tanstack/react-router'

const rootRoute = createRootRoute({
  component: () => (
    <>
      <nav style={{ display: 'flex', gap: 12 }}>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <Outlet />
    </>
  ),
})

const indexRoute = createRoute({ getParentRoute: () => rootRoute, path: '/', component: () => <h2>Home</h2> })
// TODO 4: create an aboutRoute at path "/about"

const routeTree = rootRoute.addChildren([indexRoute /*, aboutRoute */])
const router = createRouter({ routeTree })

export default function App() {
  return <RouterProvider router={router} />
}
```

> Try Option A first (most common in the wild), then swap `App.jsx` to Option B to feel the difference. Keep both in the same folder as `AppReactRouter.jsx` / `AppTanStack.jsx` and switch which one `main.jsx` imports.

## Your turn

1. Complete Option A fully: navigation works, `/users/42` shows the id, unknown routes show 404.
2. Complete TODO 4 in Option B and route between Home/About.
3. Note the difference: TanStack gives you typed `Link` targets; a typo in a path is a compile-time error.
4. Commit.

**Done looks like:** clicking links changes the view without a page reload in both routers; the URL param renders.

## Which should you learn first?

Learn **React Router** first — it's the most common in job postings and tutorials. Reach for **TanStack Router** when type-safe params/search matter to your team.

---

Next: [Server State: TanStack Query vs SWR vs RTK Query](Data-Fetching) →
