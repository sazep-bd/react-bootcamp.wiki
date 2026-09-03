# Tabs: One Active Index

> **Section 3.5 · Chapter 2**

Tabs let users switch between panels showing one at a time. The whole component is driven by a single piece of state — the **active index** — exactly like the [wizard's step](Multi-Step-Modal). This chapter also introduces the **compound component** pattern (`<Tabs>`, `<TabList>`, `<Tab>`, `<TabPanel>`) that real UI kits use.

## Concept

The naive version is just state + conditional rendering:

```jsx
const [active, setActive] = useState(0)
// render buttons; the active one is highlighted; show panels[active]
```

The scalable version shares that state through [context](useContext) so the sub-components stay in sync without prop drilling — the **compound component** pattern:

```jsx
<Tabs>
  <TabList>
    <Tab index={0}>Profile</Tab>
    <Tab index={1}>Settings</Tab>
  </TabList>
  <TabPanel index={0}>...</TabPanel>
  <TabPanel index={1}>...</TabPanel>
</Tabs>
```

## Run it

```bash
npm create vite@latest 31-tabs -- --template react
cd 31-tabs && npm install && npm run dev
```

**`src/components/Tabs.jsx`** — compound components sharing state via context (complete TODOs):

```jsx
import { createContext, useContext, useState } from 'react'

const TabsContext = createContext(null)

export function Tabs({ children, defaultIndex = 0 }) {
  const [active, setActive] = useState(defaultIndex)
  // TODO 1: provide { active, setActive } through TabsContext
  return <div>{children}</div>
}

export function TabList({ children }) {
  return <div role="tablist" style={{ display: 'flex', gap: 8, borderBottom: '1px solid #ddd' }}>{children}</div>
}

export function Tab({ index, children }) {
  const { active, setActive } = useContext(TabsContext)
  const selected = active === index
  return (
    <button
      role="tab"
      aria-selected={selected}
      onClick={() => setActive(index)}
      style={{
        border: 'none', background: 'none', padding: '8px 12px', cursor: 'pointer',
        borderBottom: selected ? '2px solid #4f46e5' : '2px solid transparent',
        fontWeight: selected ? 600 : 400,
      }}
    >
      {children}
    </button>
  )
}

export function TabPanel({ index, children }) {
  const { active } = useContext(TabsContext)
  // TODO 2: render children only when active === index (return null otherwise)
  return <div role="tabpanel" style={{ padding: 16 }}>{children}</div>
}
```

**`src/App.jsx`**:

```jsx
import { Tabs, TabList, Tab, TabPanel } from './components/Tabs'
import './App.css'

export default function App() {
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui', maxWidth: 480 }}>
      <h1>Tabs</h1>
      <Tabs defaultIndex={0}>
        <TabList>
          <Tab index={0}>Profile</Tab>
          <Tab index={1}>Settings</Tab>
          {/* TODO 3: add a third Tab (index 2) labeled "Billing" */}
        </TabList>

        <TabPanel index={0}><p>Your profile info.</p></TabPanel>
        <TabPanel index={1}><p>App settings.</p></TabPanel>
        {/* TODO 4: add the matching TabPanel for index 2 */}
      </Tabs>
    </main>
  )
}
```

## Your turn

1. Complete TODO 1–4.
2. Confirm exactly one panel shows at a time and the active tab is underlined.
3. **Accessibility bonus (TODO 5):** add keyboard support — on the `TabList`, handle `ArrowRight`/`ArrowLeft` to move `active`. Hint: put an `onKeyDown` on the tablist and clamp the index.
4. Commit.

**Done looks like:** clicking tabs (and, for the bonus, arrow keys) switches the visible panel, with the active tab visually marked.

## Why context here?

Without context, `Tabs` would have to clone children and inject `active`/`setActive` props into each `Tab` and `TabPanel` — awkward and brittle. Context lets any descendant read the shared state directly. This is the same pattern MUI/Chakra tabs use internally.

## Related

- Same single-index-state idea as the [Multi-Step Modal](Multi-Step-Modal).
- Built on [useContext](useContext) and [Conditional Rendering](Conditional-Rendering).

---

Next: [Accordion](Component-Accordion) →
