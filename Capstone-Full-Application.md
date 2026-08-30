# Capstone: Build a Full Application

> **Section 5 · Final Chapter**

Time to combine everything into one real application: **"IssueTracker"** — a small app to browse, create, and manage issues. It uses routing, server state, global state, a form library, styling, a UI kit, and tests. This is the chapter where the fundamentals meet the ecosystem.

## What you'll build

A multi-page app:

- **/** — list of issues (fetched from an API), with filtering
- **/issues/:id** — issue detail
- **/new** — create an issue (validated form)
- A global UI store for theme + toast notifications

## The stack (our recommended defaults)

| Concern | Library | Chapter |
|--------|---------|---------|
| Routing | React Router | [Routing](Routing) |
| Server state | TanStack Query | [Data Fetching](Data-Fetching) |
| Global client state | Zustand | [State Management](State-Management) |
| Forms | React Hook Form + Zod | [Form Libraries](Form-Libraries) |
| Styling | Tailwind CSS | [Styling](Styling) |
| UI components | shadcn/ui (optional) | [UI Kits](UI-Kits) |
| Tests | Vitest + RTL | [Testing](Testing) |

> You may swap any option for a competitor you preferred while learning. The point is to integrate the pieces.

## Run it

```bash
npm create vite@latest 99-capstone -- --template react
cd 99-capstone && npm install
npm install react-router-dom @tanstack/react-query zustand react-hook-form zod @hookform/resolvers
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
npm run dev
```

We'll use a fake API. You can use [MSW](https://mswjs.io) later, but to start, a simple in-memory module keeps focus on React.

## Project structure

```
99-capstone/src/
├─ main.jsx          # providers: Router + QueryClient
├─ App.jsx           # routes + layout
├─ api/issues.js     # fake async API (provided)
├─ store/ui.js       # Zustand store (theme, toasts)
├─ pages/
│  ├─ IssueList.jsx
│  ├─ IssueDetail.jsx
│  └─ NewIssue.jsx
└─ components/
   ├─ Layout.jsx     # nav + <Outlet/> + footer
   └─ Toast.jsx
```

## Provided: the fake API

**`src/api/issues.js`** (this file is complete — no TODOs):

```js
let issues = [
  { id: 1, title: 'Login button misaligned', status: 'open', priority: 'low' },
  { id: 2, title: 'Crash on empty search', status: 'open', priority: 'high' },
  { id: 3, title: 'Add dark mode', status: 'closed', priority: 'medium' },
]
let nextId = 4
const delay = (ms) => new Promise((r) => setTimeout(r, ms))

export async function getIssues() { await delay(400); return [...issues] }
export async function getIssue(id) {
  await delay(300)
  const found = issues.find((i) => i.id === Number(id))
  if (!found) throw new Error('Issue not found')
  return found
}
export async function createIssue(data) {
  await delay(300)
  const issue = { id: nextId++, status: 'open', ...data }
  issues = [issue, ...issues]
  return issue
}
```

## Milestone 1 — Providers & layout

**`src/main.jsx`**:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import App from './App.jsx'
import './index.css'

const queryClient = new QueryClient()

createRoot(document.getElementById('root')).render(
  <StrictMode>
    {/* TODO 1: nest <BrowserRouter> and <QueryClientProvider client={queryClient}> around <App /> */}
    <App />
  </StrictMode>,
)
```

**`src/components/Layout.jsx`**:

```jsx
import { Link, Outlet } from 'react-router-dom'

export default function Layout() {
  return (
    <div style={{ fontFamily: 'system-ui', maxWidth: 720, margin: '0 auto', padding: '1rem' }}>
      <header style={{ display: 'flex', gap: 16, borderBottom: '1px solid #ddd', paddingBottom: 8 }}>
        <Link to="/">Issues</Link>
        {/* TODO 2: add a link to "/new" labeled "New issue" */}
      </header>
      {/* TODO 3: render <Outlet /> so child routes appear here */}
      <footer style={{ marginTop: 32, color: '#888', fontSize: 12 }}>IssueTracker — capstone</footer>
    </div>
  )
}
```

**`src/App.jsx`**:

```jsx
import { Routes, Route } from 'react-router-dom'
import Layout from './components/Layout'
import IssueList from './pages/IssueList'
import IssueDetail from './pages/IssueDetail'
import NewIssue from './pages/NewIssue'

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<Layout />}>
        {/* TODO 4: index route -> <IssueList />,
            "issues/:id" -> <IssueDetail />,
            "new" -> <NewIssue /> */}
        <Route index element={<IssueList />} />
      </Route>
    </Routes>
  )
}
```

## Milestone 2 — List issues (server state)

**`src/pages/IssueList.jsx`**:

```jsx
import { useQuery } from '@tanstack/react-query'
import { Link } from 'react-router-dom'
import { useState } from 'react'
import { getIssues } from '../api/issues'

export default function IssueList() {
  const [filter, setFilter] = useState('all') // all | open | closed

  // TODO 5: useQuery({ queryKey: ['issues'], queryFn: getIssues })
  const { data: issues = [], isLoading, isError } = { data: [], isLoading: true }

  if (isLoading) return <p>Loading issues…</p>
  if (isError) return <p>Failed to load.</p>

  // TODO 6: derive a filtered list based on `filter` (status === filter, or all)
  const visible = issues

  return (
    <div>
      <h1>Issues</h1>
      <div>
        {['all', 'open', 'closed'].map((f) => (
          <button key={f} onClick={() => setFilter(f)}>{f}</button>
        ))}
      </div>
      <ul>
        {visible.map((i) => (
          <li key={i.id}>
            <Link to={`/issues/${i.id}`}>{i.title}</Link> — {i.status} / {i.priority}
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## Milestone 3 — Issue detail (route param + query)

**`src/pages/IssueDetail.jsx`**:

```jsx
import { useParams, Link } from 'react-router-dom'
import { useQuery } from '@tanstack/react-query'
import { getIssue } from '../api/issues'

export default function IssueDetail() {
  const { id } = useParams()

  // TODO 7: useQuery keyed by ['issue', id], queryFn: () => getIssue(id)
  const { data: issue, isLoading, isError, error } = { isLoading: true }

  if (isLoading) return <p>Loading…</p>
  if (isError) return <p>{error.message} — <Link to="/">back</Link></p>

  return (
    <article>
      <Link to="/">← Back</Link>
      <h1>{issue.title}</h1>
      <p>Status: {issue.status}</p>
      <p>Priority: {issue.priority}</p>
    </article>
  )
}
```

## Milestone 4 — Create issue (form + mutation)

**`src/pages/NewIssue.jsx`**:

```jsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { useNavigate } from 'react-router-dom'
import { createIssue } from '../api/issues'

const schema = z.object({
  title: z.string().min(3, 'Title too short'),
  priority: z.enum(['low', 'medium', 'high']),
})

export default function NewIssue() {
  const navigate = useNavigate()
  const qc = useQueryClient()
  const { register, handleSubmit, formState: { errors } } = useForm({ resolver: zodResolver(schema) })

  const mutation = useMutation({
    mutationFn: createIssue,
    onSuccess: () => {
      // TODO 8: invalidate ['issues'] so the list refetches, then navigate('/')
      // qc.invalidateQueries({ queryKey: ['issues'] })
      // navigate('/')
    },
  })

  return (
    <form onSubmit={handleSubmit((data) => mutation.mutate(data))}>
      <h1>New issue</h1>
      {/* TODO 9: title input registered with {...register('title')} + error message */}
      <select {...register('priority')} defaultValue="low">
        <option value="low">low</option>
        <option value="medium">medium</option>
        <option value="high">high</option>
      </select>
      <button disabled={mutation.isPending}>Create</button>
    </form>
  )
}
```

## Milestone 5 — Global UI state (Zustand)

**`src/store/ui.js`**:

```js
import { create } from 'zustand'

export const useUI = create((set) => ({
  theme: 'light',
  // TODO 10: toggleTheme that flips 'light' <-> 'dark'
}))
```

Wire a theme toggle button into `Layout` that reads `useUI` and flips the theme, applying a background color to the page container.

## Milestone 6 — A test

**`src/pages/IssueList.test.jsx`** — render the list with the providers and assert an issue title appears. Reuse the Vitest setup from [Testing](Testing). Mock the API by importing the module (it's in-memory, so it "just works" in jsdom).

```jsx
// TODO 11: render <IssueList /> wrapped in a QueryClientProvider + MemoryRouter,
// wait for 'Crash on empty search' to appear, and assert it's in the document.
```

## Your turn

Work milestone by milestone, committing after each on a branch:

```bash
git switch -c chapter/capstone
# ...milestone 1...
git commit -am "feat(capstone): providers and layout"
# ...continue...
git switch main && git merge chapter/capstone
```

**Done looks like:**
- You can browse issues, filter them, open a detail page, and create a new issue that appears in the list.
- The theme toggle works via the global store.
- At least one test passes.

## Where to go next

- Swap a library for its competitor (e.g. TanStack Router, Zustand → RTK) to feel the tradeoffs.
- Replace the fake API with a real backend or [MSW](https://mswjs.io).
- Add optimistic updates to the create mutation.
- Deploy it (Vercel, Netlify, or GitHub Pages) and add the link to your repo README.
- Explore a full-stack framework built on React, like [Next.js ↗](https://nextjs.org) or [React Router (framework mode) ↗](https://reactrouter.com).

Congratulations — you've gone from `Hello, world` to a full, tested, multi-library React application, all in one Git repository. 🎉

---

[🏠 Back to Home](Home)
