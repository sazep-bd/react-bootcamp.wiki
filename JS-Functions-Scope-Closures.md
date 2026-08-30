# Functions, Scope & Closures

> **Section JS · Chapter 2**

Closures power React hooks (`useState`, `useEffect` all rely on them). If you understand closures, a lot of "weird" React behavior becomes obvious.

## Concept

**Function forms:**

```js
function add(a, b) { return a + b }        // declaration
const sub = function (a, b) { return a - b } // expression
const mul = (a, b) => a * b                // arrow (concise)
```

**Scope** — where a variable is visible. `let`/`const` are **block-scoped** (`{ }`); `var` is function-scoped (avoid `var`).

**Closure** — a function "remembers" the variables from where it was defined, even after that outer function has returned:

```js
function counter() {
  let count = 0                 // private to this closure
  return () => ++count          // inner fn closes over `count`
}
const next = counter()
next() // 1
next() // 2  <-- count persisted between calls
```

That persistence is exactly how `useState` keeps your value between renders.

## Run it

Create `js/closures.mjs`:

```js
// A. Closure basics --------------------------------------------------
function makeCounter(start = 0) {
  let count = start
  // TODO 1: return an object with increment(), decrement(), and value()
  // increment/decrement change count; value() returns it
}

const c = makeCounter(10)
// c.increment(); c.increment(); c.decrement()
// console.log(c.value()) // expect 11

// B. The classic loop gotcha ----------------------------------------
// With var, all callbacks share ONE variable. With let, each iteration
// gets its own binding.
const withVar = []
for (var i = 0; i < 3; i++) withVar.push(() => i)
console.log('var:', withVar.map((f) => f())) // [3, 3, 3]  (surprise!)

const withLet = []
for (let j = 0; j < 3; j++) withLet.push(() => j)
// TODO 2: log withLet.map(f => f()) and predict the result before running

// C. Private state via closure --------------------------------------
function createWallet() {
  let balance = 0
  return {
    deposit: (n) => (balance += n),
    // TODO 3: add getBalance() that returns balance (no direct access to `balance` from outside)
  }
}
```

Run: `node closures.mjs`

## Your turn

1. Complete the TODOs.
2. Explain to yourself why `var` logs `[3,3,3]` but `let` logs `[0,1,2]`.
3. Confirm `balance` cannot be read or written except through the returned methods.
4. Commit.

**Done looks like:** the counter and wallet keep private state, and you can articulate the var-vs-let closure difference.

## Why this matters for React

Each render, React calls your component function. The event handlers you define **close over** the props and state from *that* render. Stale-closure bugs (a handler seeing an old value) are one of the most common React confusions — and now you know the mechanism.

---

Next: [Arrays, Objects & Destructuring](JS-Arrays-Objects-Destructuring) →
