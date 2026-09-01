# The DOM & the Virtual DOM

> **Section 1 · Chapter 2**

You just wrote JSX. But what does React *do* with it? This chapter explains the **DOM**, why updating it directly is slow and error-prone, and how React's **Virtual DOM** and **reconciliation** solve that. Understanding this is what makes the rest of React click: keys, immutable updates, and re-renders all trace back to here.

## The DOM

The **DOM** (Document Object Model) is the browser's live, in-memory tree of your page. Every element is a node you can read and change with JavaScript:

```js
const el = document.getElementById('count')
el.textContent = '5'          // mutating the real DOM
el.classList.add('active')
```

Directly manipulating the DOM works, but at scale it gets painful:

- **You track what changed by hand.** For a list of 100 items where one changes, you must find and update exactly that node.
- **DOM operations are relatively expensive.** Touching layout/style repeatedly can cause reflows and jank.
- **Imperative code is bug-prone.** "Find node, check current value, update if different, add/remove class…" repeated everywhere gets tangled fast.

## The Virtual DOM

React takes a **declarative** approach: you describe *what* the UI should look like for the current state, and React figures out *how* to update the DOM to match.

The **Virtual DOM (VDOM)** is a lightweight JavaScript object tree describing your UI. When you write JSX, it compiles to calls that produce these objects:

```jsx
<h1 className="title">Hello</h1>
```

becomes roughly:

```js
{ type: 'h1', props: { className: 'title', children: 'Hello' } }
```

This is just a plain object in memory — cheap to create and compare, with no browser layout cost.

## Reconciliation — the diffing process

Here's the loop that powers React:

```
state changes
   ↓
React re-runs your component → new Virtual DOM tree
   ↓
React DIFFS new tree against previous tree  (reconciliation)
   ↓
React computes the MINIMAL set of real DOM changes
   ↓
React applies only those changes to the real DOM
```

So when a component re-renders, React does **not** rebuild the whole page. It compares the new VDOM to the old one, finds the differences, and touches only the real DOM nodes that actually changed.

> "Re-render" means React **called your function again and produced a new VDOM** — it does **not** mean the browser repainted everything. That distinction is the source of a lot of confusion.

### Why keys matter (now it makes sense)

To diff a list efficiently, React needs to know which item is which across renders. That's what [keys](Lists-And-Keys) are for: a stable `key` lets React match old and new items and move/update instead of destroying and recreating them. Using the array index as a key breaks this when items reorder — because you already understand the diff, you now understand the bug.

### Why immutability matters

React decides whether to re-render partly by comparing references (`prevProps === nextProps`, `prevState === nextState`). If you **mutate** an object/array in place, the reference is unchanged and React may skip an update. That's why you always create **new** arrays/objects (`[...items]`, `{...obj}`) — a new reference signals "this changed." This is the same immutability rule from [State & useState](State-And-useState) and [useReducer](useReducer), now with its reason.

## Run it — see the difference yourself

We'll build the *same* counter twice: once with raw DOM manipulation, once with React, and watch what actually updates in DevTools.

```bash
npm create vite@latest 01b-virtual-dom -- --template react
cd 01b-virtual-dom && npm install && npm run dev
```

**Part A — the imperative DOM way (vanilla JS)**

Create `public/vanilla.html` and open it directly in the browser:

```html
<!doctype html>
<html>
  <body>
    <p>Count: <span id="count">0</span></p>
    <p>Time: <span id="time"></span></p>
    <button id="inc">+1</button>
    <script>
      let count = 0
      const countEl = document.getElementById('count')
      const timeEl = document.getElementById('time')

      // TODO 1: on #inc click, increment count and set countEl.textContent by hand
      document.getElementById('inc').addEventListener('click', () => {
        // count++; countEl.textContent = count
      })

      // update the time every second — note you must target exactly this node
      setInterval(() => { timeEl.textContent = new Date().toLocaleTimeString() }, 1000)
    </script>
  </body>
</html>
```

Notice: *you* decide which node to touch and when. Miss one and the UI goes stale.

**Part B — the declarative React way**

Replace `src/App.jsx`:

```jsx
import { useState, useEffect } from 'react'

export default function App() {
  const [count, setCount] = useState(0)
  const [time, setTime] = useState(new Date().toLocaleTimeString())

  useEffect(() => {
    const id = setInterval(() => setTime(new Date().toLocaleTimeString()), 1000)
    return () => clearInterval(id)
  }, [])

  // TODO 2: render "Count: {count}", "Time: {time}", and a +1 button.
  // You describe the UI for the current state — you never touch a DOM node directly.
  return null
}
```

## Watch reconciliation happen

1. Run Part B. Open DevTools → **Elements** tab.
2. Enable **"Highlight updates when components render"** in the React DevTools ⚛️ settings (or watch the Elements panel flash the nodes that change).
3. Let the clock tick and click +1. **Only** the `<span>` text nodes that changed flash — not the whole page, not the button.
4. That flash *is* React applying the minimal diff computed by reconciliation.

## Your turn

1. Complete TODO 1 (vanilla) and TODO 2 (React).
2. In Part A, deliberately forget to update `countEl.textContent` in the click handler — see the count go stale even though the variable changed. This is the class of bug React eliminates.
3. In Part B, use the DevTools update highlighting to confirm only the changed text nodes update each second.
4. Commit:

```bash
git add 01b-virtual-dom
git commit -m "feat(vdom): compare raw DOM vs React reconciliation"
```

**Done looks like:** both counters work, and you can point to exactly which DOM nodes React updates (and explain why it's only those).

## Common misconceptions

- **"The Virtual DOM is faster than the DOM."** Not quite — the VDOM is an *abstraction* that lets React batch and minimize real DOM work and lets *you* write declarative code. Hand-optimized vanilla DOM can be faster in a micro-benchmark; the VDOM wins on maintainability at app scale.
- **"A re-render repaints the whole screen."** No. A re-render produces a new VDOM; only the diffed changes hit the real DOM. See [Performance](Performance) for controlling *unnecessary* re-renders.
- **"React updates the DOM synchronously on every setState."** React batches updates and flushes them efficiently (related to the [event loop](JS-Event-Loop) timing you learned earlier).

## The big picture

```
You:    describe UI as a function of state (JSX → Virtual DOM)
React:  diff new VDOM vs old (reconciliation)
React:  apply the minimal real-DOM changes
Result: you never manually touch the DOM; you just manage state
```

Every remaining chapter builds on this: change state → React re-renders → reconciliation updates only what's needed.

---

Next: [Components](Components) →
