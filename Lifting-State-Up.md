# Lifting State Up

> **Section 3 · Chapter 3**

When two components need to share or stay in sync with the same data, you move (**lift**) that state to their nearest common **parent**. The parent owns the state and passes it down as props, along with callbacks to update it.

## Concept

Instead of each child holding its own copy:

```jsx
function Parent() {
  const [value, setValue] = useState('')
  return (
    <>
      <Input value={value} onChange={setValue} />
      <Preview value={value} />
    </>
  )
}
```

- State lives in the **common parent**.
- Data flows **down** via props (`value`).
- Changes flow **up** via callbacks (`onChange`).

This is the "data down, actions up" pattern — the backbone of React apps before you reach for a state library.

## Run it

```bash
npm create vite@latest 18-lifting-state -- --template react
cd 18-lifting-state && npm install && npm run dev
```

Build a temperature converter where Celsius and Fahrenheit inputs stay in sync.

**`src/components/TempInput.jsx`** (complete TODOs):

```jsx
export default function TempInput({ scale, value, onChange }) {
  return (
    <label>
      {scale === 'c' ? 'Celsius' : 'Fahrenheit'}:{' '}
      {/* TODO 1: controlled input — value={value}, onChange calls onChange(e.target.value) */}
      <input />
    </label>
  )
}
```

**`src/App.jsx`**:

```jsx
import { useState } from 'react'
import TempInput from './components/TempInput'
import './App.css'

const toF = (c) => (c * 9) / 5 + 32
const toC = (f) => ((f - 32) * 5) / 9
const round = (n) => (Number.isNaN(n) ? '' : Math.round(n * 10) / 10)

export default function App() {
  // single source of truth: store the celsius value and which field was last edited
  const [temperature, setTemperature] = useState('')
  const [scale, setScale] = useState('c')

  const celsius = scale === 'f' ? round(toC(parseFloat(temperature))) : temperature
  const fahrenheit = scale === 'c' ? round(toF(parseFloat(temperature))) : temperature

  function handleCelsius(v) {
    // TODO 2: setScale('c') and setTemperature(v)
  }

  function handleFahrenheit(v) {
    // TODO 3: setScale('f') and setTemperature(v)
  }

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>Temperature converter</h1>
      <TempInput scale="c" value={celsius} onChange={handleCelsius} />
      <br />
      <TempInput scale="f" value={fahrenheit} onChange={handleFahrenheit} />
      {/* TODO 4: below, show "Water would boil" if celsius >= 100 */}
    </main>
  )
}
```

## Your turn

1. Complete all TODOs. Typing in either field should update the other instantly.
2. Confirm the "boil" message appears at 100°C / 212°F.
3. In **⚛️ Components**, select `App` and watch the single shared state drive both inputs.
4. Commit.

**Done looks like:** two inputs kept in perfect sync by one piece of state living in the parent.

## When lifting hurts

If you find yourself passing the same props through many intermediate layers, that's **prop drilling** — consider [useContext](useContext) or a [state management library](State-Management).

---

Next: [Error Boundaries](Error-Boundaries) →
