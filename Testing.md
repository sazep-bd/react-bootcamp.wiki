# Testing: Vitest & React Testing Library vs Jest

> **Section 4 · Chapter 7**

Tests give you confidence to change code without breaking things. In React, you mostly write **component tests** that render a component and assert on what the user sees and can do. The go-to approach is **React Testing Library (RTL)** driven by a test runner — **Vitest** (Vite-native) or **Jest** (the long-time standard).

## The contenders

| | **Vitest** | **Jest** |
|--|-----------|----------|
| Fit with Vite | Native, shares Vite config | Needs extra config |
| Speed | Fast (esbuild/Vite) | Fast enough |
| API | Jest-compatible (`describe`/`it`/`expect`) | The API Vitest mimics |
| Best when… | Vite projects (like ours) | Existing Jest setups, CRA legacy |

**React Testing Library** is used with either. Its philosophy: test behavior the way a user experiences it (query by role/label/text), not implementation details. _Rephrased for compliance with licensing restrictions._ Sources: [Vitest ↗](https://vitest.dev), [Jest ↗](https://jestjs.io), [Testing Library ↗](https://testing-library.com).

Since our repo is Vite-based, we use **Vitest + RTL**.

## Run it

```bash
npm create vite@latest 27-testing -- --template react
cd 27-testing && npm install
npm install -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

Configure Vitest in `vite.config.js`:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/setupTests.js',
  },
})
```

**`src/setupTests.js`**:

```js
import '@testing-library/jest-dom'
```

Add a test script to `package.json`:

```json
{ "scripts": { "test": "vitest" } }
```

## The component under test

**`src/Counter.jsx`**:

```jsx
import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
      {/* TODO 1: add a "Reset" button that sets count back to 0 */}
    </div>
  )
}
```

## The test

**`src/Counter.test.jsx`** (complete TODOs):

```jsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect } from 'vitest'
import Counter from './Counter'

describe('Counter', () => {
  it('starts at 0', () => {
    render(<Counter />)
    // query by what the user sees
    expect(screen.getByText('Count: 0')).toBeInTheDocument()
  })

  it('increments when the button is clicked', async () => {
    const user = userEvent.setup()
    render(<Counter />)
    // TODO 2: click the button found by role 'button', name 'Increment'
    // await user.click(screen.getByRole('button', { name: 'Increment' }))
    // TODO 3: assert the text now reads 'Count: 1'
  })

  it('resets to 0', async () => {
    const user = userEvent.setup()
    render(<Counter />)
    // TODO 4: increment once, then click Reset, then assert 'Count: 0'
  })
})
```

Run it:

```bash
npm test -- --run     # single run (no watch mode)
```

> Use `--run` so it doesn't stay in watch mode in a non-interactive terminal.

## Your turn

1. Add the Reset button (TODO 1) and complete the tests (TODO 2–4).
2. Run `npm test -- --run` and get all tests green.
3. Break the component on purpose (e.g. start count at 1) and watch a test fail — that's the safety net working.
4. Commit.

**Done looks like:** three passing tests that render the component and assert on user-visible text and interactions.

## Good testing habits

- Query by **role/label/text**, not by class or test id when you can — it mirrors how users and assistive tech find things.
- Test **behavior**, not internals (don't assert on state variable names).
- Use `userEvent` (realistic interactions) over `fireEvent` where possible.

---

You've surveyed the ecosystem. One more concept before you build: [SSR vs CSR vs SSG: Rendering Strategies](SSR-CSR-SSG) →
