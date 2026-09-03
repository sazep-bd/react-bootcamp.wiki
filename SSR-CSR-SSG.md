# SSR vs CSR vs SSG: Rendering Strategies

> **Section 4 · Chapter 8**

Every React app you've built so far runs entirely in the browser — the server just sends a near-empty HTML file and JavaScript does all the work. That's **Client-Side Rendering (CSR)**. It's not the only option. This chapter explains the three main strategies, shows you how to *see* the difference in the browser, and walks through a working Next.js demo that lets you feel SSR and SSG hands-on.

## The three strategies

### CSR — Client-Side Rendering

The server sends one HTML file that looks like this:

```html
<!doctype html>
<html>
  <body>
    <div id="root"></div>        <!-- empty -->
    <script src="/assets/index.js"></script>
  </body>
</html>
```

The browser downloads the JS bundle, executes React, and builds the DOM entirely in the browser. This is what every Vite project in this bootcamp does.

**Characteristics:**
- First paint is a blank (or spinner) page — content appears after JS loads.
- Fast, snappy navigation after the first load (no server round-trips).
- Poor out-of-the-box SEO for crawlers that don't execute JS.
- Simple to deploy (static files only, e.g. Netlify, GitHub Pages).

### SSR — Server-Side Rendering

On every request the server runs your React components and returns **fully rendered HTML**. The browser paints content immediately, then the JavaScript downloads and **hydrates** the static HTML into a live React app.

```
Request → Server runs React → Full HTML response → Browser paints → JS loads → Hydration
```

**Characteristics:**
- Faster First Contentful Paint (FCP) — the user sees real content before JS finishes.
- Good SEO — crawlers get fully-rendered HTML.
- Every request hits the server; needs a Node.js (or similar) runtime to deploy.
- Slightly more complex mental model: components run on the server *and* the client.

### SSG — Static Site Generation

Components are rendered **at build time**, producing pre-built HTML files. The server then just serves those static files — no React runs per-request.

```
npm run build → React runs once → Static HTML files → Deploy to CDN → Browser paints instantly
```

**Characteristics:**
- Fastest possible TTFB (files served from CDN edge).
- Great SEO.
- Content is stale until the next build (unless you use Incremental Static Regeneration / ISR).
- Perfect for blogs, docs, marketing pages — anything that doesn't change per-user.

## Hydration explained

With SSR and SSG, the server sends real HTML. But that HTML is "inert" — no React event listeners, no state. **Hydration** is the process of React loading on the client, walking the existing DOM, and attaching event listeners to match the server-rendered tree.

```
Server HTML (static, visible) + React JS (downloaded) → Hydrated app (interactive)
```

If the server-rendered HTML doesn't match what React would render on the client, you get a **hydration mismatch** warning in the console — a common gotcha when accessing `window` or `Date` directly in a server component.

## Comparison table

| | CSR | SSR | SSG |
|--|-----|-----|-----|
| Where React runs | Browser only | Server + Browser | Build time + Browser |
| First paint speed | Slower (blank first) | Fast | Fastest |
| SEO | Poor (without workarounds) | Excellent | Excellent |
| Deployment | Static files | Node.js server | Static files |
| Stale content | Never | Never | Until next build |
| Best for | Dashboards, auth-gated apps | E-commerce, social, news | Blogs, docs, marketing |

## The frameworks

| Framework | Default strategy | Notes |
|-----------|-----------------|-------|
| **Vite (bare)** | CSR | What you've used all bootcamp |
| **Next.js** | SSR + SSG per route | Most popular, App Router (RSC) or Pages Router |
| **React Router v7 (framework mode)** | SSR | Full-stack, file-based routing |
| **Astro** | SSG + optional SSR | Multi-framework, React as one option |
| **Remix** | SSR | Merged into React Router v7 |

## Run it — Next.js demo

We use **Next.js with the App Router** because it lets you mix SSR, SSG, and CSR in a single app by choosing where code runs.

```bash
npx create-next-app@latest 28-ssr-csr --no-git --ts false --eslint false \
  --tailwind false --src-dir false --app --import-alias "@/*"
cd 28-ssr-csr
npm run dev
```

Open `http://localhost:3000`.

---

### Making the boundary visible

The simplest proof that SSR is real: a `console.log` in a **Server Component** appears in your **terminal**, not in the browser console.

**`app/page.js`** (this is a Server Component by default):

```jsx
// No "use client" directive = runs on the server

export default async function HomePage() {
  // TODO 1: add console.log('👉 Running on the SERVER') here
  // Check your terminal — it appears there, not in the browser console.

  // TODO 2: try accessing window here (window.innerWidth)
  // You'll get a ReferenceError — `window` doesn't exist on the server.
  // Delete it after you've seen the error.

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Next.js Rendering Demo</h1>
      <p>This content was rendered on the server.</p>
      <p>View source (<kbd>Cmd/Ctrl+U</kbd>) — you'll see this text in the raw HTML.</p>
    </main>
  )
}
```

Open the page, check **your terminal** for the log, then do **View Source** in the browser and find the `<h1>` text inside the raw HTML. With a Vite/CSR app, View Source shows an empty `<div id="root">`.

---

### Async data fetching in a Server Component

Server Components can be `async` — you `await` data directly, no `useEffect` needed:

**`app/users/page.js`**:

```jsx
// Still a Server Component (no "use client")

async function getUsers() {
  const res = await fetch('https://jsonplaceholder.typicode.com/users', {
    // Next.js fetch extensions:
    // cache: 'no-store'         → SSR (fresh on every request)
    // next: { revalidate: 60 } → ISR (re-fetch at most every 60s)
    // (default)                → SSG (cached at build time)
    cache: 'no-store', // TODO 3: try switching to next: { revalidate: 30 } and rebuild
  })
  if (!res.ok) throw new Error('fetch failed')
  return res.json()
}

export default async function UsersPage() {
  // TODO 4: await getUsers() and render a <ul> of user names
  const users = await getUsers()

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Users (SSR)</h1>
      {/* TODO 4: map over users and render each name in an <li> */}
      <ul></ul>
    </main>
  )
}
```

---

### Client Component — where interactivity lives

Anything that needs `useState`, `useEffect`, or browser APIs must be a **Client Component**. Mark it with `"use client"` at the top.

**`app/components/Counter.js`**:

```jsx
'use client' // TODO 5: this directive is what makes it a Client Component

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)

  // TODO 6: add a console.log here — it will appear in the BROWSER console, not the terminal
  console.log('Counter rendering — browser or server?')

  return (
    <div style={{ marginTop: '1rem' }}>
      <button onClick={() => setCount((c) => c + 1)}>Count: {count}</button>
    </div>
  )
}
```

Import and render `<Counter />` inside `app/page.js`:

```jsx
import Counter from './components/Counter'

export default async function HomePage() {
  console.log('👉 Running on the SERVER')
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Next.js Rendering Demo</h1>
      <p>Server-rendered content above.</p>
      {/* TODO 7: render <Counter /> here */}
    </main>
  )
}
```

Now watch where the two `console.log`s appear:
- `HomePage`'s log → **terminal** (server)
- `Counter`'s log → **browser console** (client)

---

### SSG in practice

To see static generation, build and start the production server:

```bash
npm run build
npm start
```

Next.js prints a route manifest after build. Routes fetched with `cache: 'force-cache'` or `next: { revalidate: n }` show as **static (○)** or **ISR (◐)**; `cache: 'no-store'` routes show as **dynamic (λ)**.

```
Route (app)                Size    First Load JS
┌ ○ /                      ...     (static)
├ λ /users                 ...     (dynamic SSR)
└ ○ /_not-found            ...     (static)
```

Switch the `/users` fetch from `cache: 'no-store'` to `next: { revalidate: 60 }` and rebuild — watch it become static/ISR.

---

## Your turn

1. Complete TODO 1–7 in order.
2. Confirm via **terminal logs** that `HomePage` runs on the server and **browser console logs** that `Counter` runs on the client.
3. Do **View Source** on the page and verify the HTML contains real content (not just a `<div id="root">`).
4. In **Network** tab, compare the initial response HTML for this Next.js page vs your Vite CSR app from `00-hello-react`.
5. Switch `/users` between `cache: 'no-store'` (SSR) and `next: { revalidate: 60 }` (ISR), rebuild, and observe the route manifest.
6. Commit:

```bash
git add 28-ssr-csr
git commit -m "feat(ssr-csr): add Next.js SSR/CSR/SSG rendering demo"
```

**Done looks like:** you can point to where each `console.log` appears, explain why, and distinguish the three route types in the build output.

## Mental model: the server/client boundary

```
Server                          │  Client (browser)
────────────────────────────────┼─────────────────────────────
Server Components (default)     │  Client Components ("use client")
- async / await data directly   │  - useState, useEffect, hooks
- no window / document          │  - event listeners
- never re-render               │  - browser APIs
- smaller client bundle         │  - interactive widgets
```

A **Server Component can render a Client Component**. A Client Component *cannot* render a Server Component (it's already on the client). This tree structure is the main mental shift when moving from Vite to Next.js.

## When to pick what

```
Does it need to be interactive (state, events)?
  └─ Yes → Client Component
  └─ No  → Server Component

Does the whole app need to be public/SEO-indexed?
  └─ No (dashboard, behind auth) → CSR (Vite) is fine
  └─ Yes → SSR or SSG via a framework

Does the content change per request (logged-in user, cart)?
  └─ Yes → SSR (cache: 'no-store')
  └─ No, changes occasionally → ISR (next: { revalidate: n })
  └─ No, nearly static → SSG (build-time, no cache option)
```

## Gotchas

- Accessing `window`, `document`, or `localStorage` in a Server Component → `ReferenceError`. Move it to a Client Component or wrap in `useEffect`.
- Hydration mismatches: if your server-rendered HTML differs from what React renders on the client (e.g. you read `Date.now()` at the top level), you'll see a warning. Keep components deterministic.
- Don't reach for Next.js by default for everything. A Vite CSR app is simpler and perfectly fine for auth-gated dashboards, internal tools, and apps where SEO doesn't matter.

---

[← Testing](Testing) · Next: [React in Context: Other UI Libraries](React-In-Context-Other-UI-Libraries) →
