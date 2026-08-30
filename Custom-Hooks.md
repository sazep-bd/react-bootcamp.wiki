# Custom Hooks

> **Section 2 · Chapter 6**

A **custom hook** is a function whose name starts with `use` and that calls other hooks. It lets you **extract and reuse stateful logic** between components without repeating yourself. This is one of React's most powerful patterns.

## Concept

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial)
  const toggle = () => setOn((v) => !v)
  return [on, toggle]
}

// use it like any hook
const [isOpen, toggleOpen] = useToggle()
```

Rules:

1. Name must start with **`use`** (so the linter enforces the rules of hooks).
2. It can call other hooks (`useState`, `useEffect`, even other custom hooks).
3. Each component using the hook gets its **own** independent state.
4. Return whatever shape is convenient — a value, an array, or an object.

## Run it

```bash
npm create vite@latest 15-custom-hooks -- --template react
cd 15-custom-hooks && npm install && npm run dev
```

**`src/hooks/useLocalStorage.js`** (complete TODOs):

```js
import { useState, useEffect } from 'react'

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    // TODO 1: read the stored JSON from localStorage.getItem(key).
    // If present, JSON.parse it; otherwise return initialValue.
    const stored = localStorage.getItem(key)
    return stored ? JSON.parse(stored) : initialValue
  })

  // TODO 2: whenever `key` or `value` changes, write it back:
  // localStorage.setItem(key, JSON.stringify(value))
  useEffect(() => {
    // ...
  }, [key, value])

  return [value, setValue]
}
```

**`src/hooks/useWindowWidth.js`**:

```js
import { useState, useEffect } from 'react'

export function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth)

  useEffect(() => {
    // TODO 3: subscribe to the window 'resize' event, update width,
    // and RETURN a cleanup that removes the listener.
  }, [])

  return width
}
```

**`src/App.jsx`**:

```jsx
import { useLocalStorage } from './hooks/useLocalStorage'
import { useWindowWidth } from './hooks/useWindowWidth'
import './App.css'

export default function App() {
  const [name, setName] = useLocalStorage('name', '')
  const width = useWindowWidth()

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Custom Hooks</h1>
      <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Persists on reload" />
      <p>Hello, {name || 'stranger'}</p>
      <p>Window width: {width}px (resize the window)</p>
    </main>
  )
}
```

## Your turn

1. Complete all TODOs.
2. Type your name, **reload the page** — it should still be there (localStorage hook works).
3. Resize the browser — the width should update live, and there should be no listener leak (cleanup).
4. Commit.

**Done looks like:** one hook persists input across reloads, another tracks window width, both reusable in any component.

## Why this matters

Custom hooks are how the ecosystem shares logic. Most libraries in Section 4 expose their features as hooks: `useQuery`, `useForm`, `useNavigate`, `useSelector`. You already know how to read and use them.

---

You finished Hooks & Effects! Next: [Forms & Controlled Inputs](Forms-And-Controlled-Inputs) →
