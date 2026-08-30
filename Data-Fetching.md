# Server State: TanStack Query vs SWR vs RTK Query

> **Section 4 · Chapter 2**

Fetching data from an API is different from local UI state: it's **async**, can fail, needs caching, refetching, and deduplication. Doing this by hand with `useEffect` + `useState` quickly gets messy. **Server-state libraries** handle caching, loading/error states, refetching, and staleness for you.

## The contenders

| | **TanStack Query** | **SWR** | **RTK Query** |
|--|-------------------|---------|---------------|
| From | TanStack | Vercel | Redux Toolkit team |
| Best when… | Rich caching needs, any stack | Lightweight, simple needs | You already use Redux Toolkit |
| API | `useQuery` / `useMutation` | `useSWR` | generated hooks from an API slice |
| Caching | Powerful, configurable | Simple, effective | Integrated with Redux store |

The community consensus in 2026: keep **local UI state** in components, **global client state** in a store (next chapter), and **server state** in a dedicated tool like TanStack Query. _Rephrased for compliance with licensing restrictions._ See [TanStack Query ↗](https://tanstack.com/query), [SWR ↗](https://swr.vercel.app), [RTK Query ↗](https://redux-toolkit.js.org/rtk-query/overview).

## The naive way (what we're replacing)

```jsx
const [data, setData] = useState(null)
const [loading, setLoading] = useState(true)
const [error, setError] = useState(null)
useEffect(() => {
  fetch(url).then(r => r.json()).then(setData).catch(setError).finally(() => setLoading(false))
}, [url])
// no caching, no dedup, no refetch, no retry...
```

## Run it

```bash
npm create vite@latest 22-data-fetching -- --template react
cd 22-data-fetching && npm install && npm run dev
```

---

## Option A — TanStack Query (recommended default)

```bash
npm install @tanstack/react-query
```

**`src/main.jsx`**:

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import App from './App.jsx'

const queryClient = new QueryClient()

createRoot(document.getElementById('root')).render(
  <StrictMode>
    {/* TODO 1: wrap <App /> in <QueryClientProvider client={queryClient}> */}
    <App />
  </StrictMode>,
)
```

**`src/App.jsx`**:

```jsx
import { useQuery } from '@tanstack/react-query'

async function fetchUsers() {
  const res = await fetch('https://jsonplaceholder.typicode.com/users')
  if (!res.ok) throw new Error('Network error')
  return res.json()
}

export default function App() {
  // TODO 2: call useQuery({ queryKey: ['users'], queryFn: fetchUsers })
  // destructure { data, isLoading, isError, error, refetch }
  const { data, isLoading, isError, error, refetch } = { data: [], isLoading: true, isError: false }

  if (isLoading) return <p>Loading…</p>
  if (isError) return <p>Error: {error.message}</p>

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <button onClick={() => refetch()}>Refetch</button>
      <ul>
        {/* TODO 3: render each user's name */}
      </ul>
    </main>
  )
}
```

Open the **Network** tab: navigate away and back (or refocus the window) and watch how the cache prevents redundant requests.

---

## Option B — SWR (lightweight)

```bash
npm install swr
```

```jsx
import useSWR from 'swr'

const fetcher = (url) => fetch(url).then((r) => r.json())

export default function App() {
  // TODO 4: const { data, error, isLoading } = useSWR('https://.../users', fetcher)
  // then render loading / error / list just like Option A
  return null
}
```

---

## Option C — RTK Query (if you use Redux)

Briefly: you define an "API slice" with endpoints, and RTK Query **generates hooks** like `useGetUsersQuery()`. Caching lives in the Redux store. Choose this only when Redux Toolkit is already your global-state tool (next chapter).

## Your turn

1. Complete Option A (TanStack Query) fully — list renders, refetch works, no manual loading flags scattered around.
2. Do Option B (SWR) in the same folder as `AppSWR.jsx` and compare the ergonomics.
3. In the Network tab, observe caching/deduplication.
4. Commit.

**Done looks like:** users load with proper loading/error states and caching, with far less code than the naive `useEffect` version.

## Rule of thumb

Don't manage server data with `useState`. Use a server-state library. TanStack Query is the safe default; SWR if you want minimal; RTK Query if you're already on Redux.

---

Next: [Global State: Redux Toolkit vs Zustand vs Jotai](State-Management) →
