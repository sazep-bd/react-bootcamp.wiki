# Error Boundaries

> **Section 3 · Chapter 4**

A JavaScript error during rendering can crash your whole React tree (a blank page). An **error boundary** is a component that catches errors in its child tree and shows a fallback UI instead — so one broken widget doesn't take down the app.

## Concept

Error boundaries must be **class components** (this is the one place you still need a class), because they use lifecycle methods React provides only for classes:

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false }

  static getDerivedStateFromError() {
    return { hasError: true } // switch to fallback on error
  }

  componentDidCatch(error, info) {
    // log to your monitoring service here
    console.error(error, info)
  }

  render() {
    if (this.state.hasError) return this.props.fallback
    return this.props.children
  }
}
```

What they catch: errors thrown during **rendering**, in **lifecycle methods**, and in constructors of the tree below them.

What they **don't** catch: event handlers (use try/catch there), async code, server rendering, and errors in the boundary itself.

> In real projects, most people use the [`react-error-boundary`](https://github.com/bvaughn/react-error-boundary) package for a hook-friendly API. We build one by hand here to understand the mechanism.

## Run it

```bash
npm create vite@latest 19-error-boundary -- --template react
cd 19-error-boundary && npm install && npm run dev
```

**`src/ErrorBoundary.jsx`** (complete TODOs):

```jsx
import { Component } from 'react'

export default class ErrorBoundary extends Component {
  state = { hasError: false, message: '' }

  static getDerivedStateFromError(error) {
    // TODO 1: return the next state indicating an error, capturing error.message
    // return { hasError: true, message: error.message }
    return { hasError: false, message: '' }
  }

  componentDidCatch(error, info) {
    // TODO 2: console.error(error, info) — pretend this is your logging service
  }

  handleReset = () => this.setState({ hasError: false, message: '' })

  render() {
    if (this.state.hasError) {
      return (
        <div style={{ border: '2px solid crimson', padding: 16 }}>
          <h3>Something went wrong.</h3>
          <p>{this.state.message}</p>
          {/* TODO 3: a "Try again" button that calls this.handleReset */}
        </div>
      )
    }
    return this.props.children
  }
}
```

**`src/App.jsx`**:

```jsx
import { useState } from 'react'
import ErrorBoundary from './ErrorBoundary'
import './App.css'

function Buggy({ crash }) {
  if (crash) {
    // TODO 4: throw a new Error('Boom! Buggy crashed.') when crash is true
  }
  return <p>✅ Buggy is fine</p>
}

export default function App() {
  const [crash, setCrash] = useState(false)
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Error boundary demo</h1>
      <button onClick={() => setCrash(true)}>Break it</button>

      {/* TODO 5: wrap <Buggy crash={crash} /> in <ErrorBoundary> */}
      <Buggy crash={crash} />

      <p>This text outside the boundary keeps working.</p>
    </main>
  )
}
```

## Your turn

1. Complete all TODOs.
2. Click "Break it": the `Buggy` area should show the fallback, while the rest of the page still works.
3. Click "Try again" and confirm recovery.
4. Commit.

**Done looks like:** a crashing child is contained to its boundary, with a working reset — the app never goes fully blank.

## Placement strategy

Put a top-level boundary around the whole app for a friendly crash screen, and smaller boundaries around independent widgets (a chart, a comment feed) so a failure in one doesn't blank the others.

---

Next: [Performance & React.memo](Performance) →
