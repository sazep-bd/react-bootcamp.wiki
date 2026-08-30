# useContext: Avoiding Prop Drilling

> **Section 2 · Chapter 3**

When many nested components need the same data (theme, current user, language), threading props through every level — **prop drilling** — gets painful. **Context** lets a provider share a value with any descendant, no matter how deep, without passing props manually.

## Concept

Three steps:

```jsx
// 1. create
import { createContext, useContext } from 'react'
const ThemeContext = createContext('light')

// 2. provide (near the top)
<ThemeContext.Provider value="dark">
  <App />
</ThemeContext.Provider>

// 3. consume (anywhere below)
function Button() {
  const theme = useContext(ThemeContext)
  return <button className={theme}>Click</button>
}
```

When to use context: **low-frequency, broadly-needed** data (theme, auth, locale). For frequently-changing or large app state, prefer the dedicated libraries in [State Management](State-Management).

## Run it

```bash
npm create vite@latest 12-usecontext -- --template react
cd 12-usecontext && npm install && npm run dev
```

**`src/ThemeContext.jsx`** (complete TODOs):

```jsx
import { createContext, useContext, useState } from 'react'

const ThemeContext = createContext(null)

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light')
  const toggle = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'))

  // TODO 1: provide { theme, toggle } as the context value
  return (
    // <ThemeContext.Provider value={...}>{children}</ThemeContext.Provider>
    <>{children}</>
  )
}

// TODO 2: export a custom hook useTheme() that returns useContext(ThemeContext)
// export function useTheme() { ... }
```

**`src/App.jsx`**:

```jsx
import { ThemeProvider } from './ThemeContext'
// TODO 3: import useTheme
import './App.css'

function Toolbar() {
  return <div><DeepButton /></div>
}

function DeepButton() {
  // TODO 4: read { theme, toggle } via useTheme()
  // const { theme, toggle } = useTheme()
  const theme = 'light', toggle = () => {}

  const styles = {
    background: theme === 'dark' ? '#222' : '#eee',
    color: theme === 'dark' ? '#fff' : '#000',
    padding: '1rem',
  }
  return <button style={styles} onClick={toggle}>Theme: {theme} (click to toggle)</button>
}

export default function App() {
  return (
    <ThemeProvider>
      <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
        <h1>Context demo — no prop drilling</h1>
        <Toolbar />
      </main>
    </ThemeProvider>
  )
}
```

## Your turn

1. Complete all TODOs. Notice `DeepButton` gets `theme` without any component passing it as a prop.
2. Click the button and confirm the theme flips.
3. In **⚛️ Components**, select `ThemeProvider` and watch its state change.
4. Commit.

**Done looks like:** a deeply-nested button reads and toggles the theme purely through context.

## Gotchas

- Every consumer re-renders when the provider's `value` changes. Keep context values reasonably stable and split contexts by concern.
- Wrapping the value in a custom hook (`useTheme`) is a common, clean pattern — it also lets you throw a helpful error if used outside the provider.

---

Next: [useReducer: Structured State](useReducer) →
