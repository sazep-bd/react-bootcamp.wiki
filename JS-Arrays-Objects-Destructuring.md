# Arrays, Objects & Destructuring

> **Section JS · Chapter 3**

React code is full of `map`, `filter`, spread (`...`), and destructuring. You render lists with `map`, update state immutably with spread, and pull props out with destructuring. Master these and JSX reads naturally.

## Concept

**Array methods** (they return new arrays — no mutation):

```js
const nums = [1, 2, 3, 4]
nums.map((n) => n * 2)          // [2,4,6,8]  transform
nums.filter((n) => n % 2 === 0) // [2,4]      keep some
nums.reduce((sum, n) => sum + n, 0) // 10     fold to one value
nums.find((n) => n > 2)         // 3          first match
```

**Destructuring** — pull values out by position/name:

```js
const [first, second] = ['a', 'b']        // arrays by position
const { name, age } = { name: 'Ada', age: 36 } // objects by key
const [value, setValue] = useState(0)     // <-- this is array destructuring!
function Card({ title }) {}                // <-- props destructuring
```

**Spread / rest** — copy and merge without mutating:

```js
const more = [...nums, 5]                  // new array
const updated = { ...user, age: 37 }       // new object, one field changed
const [head, ...tail] = [1, 2, 3]          // head=1, tail=[2,3]
```

Immutability matters: React detects changes by comparing references, so you create **new** arrays/objects rather than mutating existing ones.

## Run it

Create `js/collections.mjs`:

```js
const users = [
  { id: 1, name: 'Ada', active: true, points: 50 },
  { id: 2, name: 'Alan', active: false, points: 20 },
  { id: 3, name: 'Grace', active: true, points: 80 },
]

// TODO 1: get an array of just the names -> ['Ada', 'Alan', 'Grace']
// const names = users.map(...)

// TODO 2: get only the active users
// const active = users.filter(...)

// TODO 3: total points across all users using reduce -> 150

// TODO 4: destructure the first user's name and points into variables

// TODO 5: immutably add a new user (spread) into a NEW array; don't mutate `users`

// TODO 6: immutably bump Ada's points to 55 using map + object spread
// const bumped = users.map(u => u.id === 1 ? { ...u, points: 55 } : u)

console.log({ /* log your results here */ })
```

Run: `node collections.mjs`

## Your turn

1. Complete all TODOs. Confirm `users` itself is never mutated (log it at the end — unchanged).
2. Chain methods for a bonus: names of active users sorted by points descending.
3. Commit.

**Done looks like:** you can transform, filter, reduce, and immutably update arrays/objects, and explain why immutability matters for React.

## Direct React payoff

- Rendering a list → `items.map(item => <Row key={item.id} {...item} />)`
- Adding to state → `setItems([...items, newItem])`
- Updating one item → `setItems(items.map(i => i.id === id ? { ...i, done: true } : i))`
- Reading props → `function Row({ name, points }) {}`

You'll use every one of these in the [Lists & Keys](Lists-And-Keys) and [useReducer](useReducer) chapters.

---

Next: [Async: Callbacks, Promises, async/await](JS-Async) →
