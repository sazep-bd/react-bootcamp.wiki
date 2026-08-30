# Props: Passing Data Down

> **Section 1 · Chapter 3**

**Props** (properties) are how a parent component passes data to a child. They flow **one way**: down. A child receives props as a single object argument and treats them as **read-only**.

## Concept

```jsx
function Greeting({ name, excited }) {
  return <h1>Hello, {name}{excited ? '!' : ''}</h1>
}

// parent passes props like HTML attributes
<Greeting name="Ada" excited={true} />
```

Key points:

- Destructure props for readability: `function X({ a, b }) {}`.
- Strings use quotes; everything else uses `{}`: `count={5}`, `items={[1,2]}`.
- **`children`** is a special prop — whatever you nest between tags:

```jsx
function Panel({ children }) {
  return <div className="panel">{children}</div>
}
<Panel><p>I'm the children</p></Panel>
```

- Provide **default values**: `function X({ size = 'md' }) {}`.

## Run it

```bash
npm create vite@latest 03-props -- --template react
cd 03-props && npm install && npm run dev
```

**`src/components/UserCard.jsx`** (complete TODOs):

```jsx
export default function UserCard({ name, role, avatarUrl, online = false }) {
  return (
    <div style={{ border: '1px solid #ddd', borderRadius: 8, padding: 16, width: 220 }}>
      {/* TODO 1: render the avatarUrl in an <img> with alt={name} */}

      {/* TODO 2: render the name in an <h3> */}

      {/* TODO 3: render the role in a <p> */}

      {/* TODO 4: show "🟢 Online" if online is true, otherwise "⚪ Offline"
          Hint: {online ? '🟢 Online' : '⚪ Offline'} */}
    </div>
  )
}
```

**`src/App.jsx`**:

```jsx
import UserCard from './components/UserCard'
import './App.css'

const users = [
  { name: 'Ada Lovelace', role: 'Engineer', avatarUrl: 'https://i.pravatar.cc/80?img=1', online: true },
  { name: 'Alan Turing', role: 'Researcher', avatarUrl: 'https://i.pravatar.cc/80?img=2' },
]

function App() {
  return (
    <div style={{ display: 'flex', gap: 16, padding: '2rem', fontFamily: 'system-ui' }}>
      {/* TODO 5: render a <UserCard /> for the first user by passing each prop */}

      {/* TODO 6: render the second user by SPREADING the object: {...users[1]} */}
    </div>
  )
}

export default App
```

## Your turn

1. Finish all TODOs. Compare TODO 5 (explicit props) vs TODO 6 (spread) — same result, less typing.
2. In **⚛️ Components**, select a `UserCard` and inspect its **props** in the panel.
3. Try changing `online` in DevTools and watch the badge update.
4. Commit.

**Done looks like:** two cards, one online and one offline, driven entirely by props.

## The golden rule

**Props are read-only.** A child must never modify its props. To change data, the *owner* of that data updates it — which needs **state**, our next topic.

---

Next: [State & the useState Hook](State-And-useState) →
