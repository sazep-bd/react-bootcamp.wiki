# Modules & `this`

> **Section JS · Chapter 7**

Two last pieces of JavaScript you meet immediately in React: **ES modules** (`import`/`export`, how every component file is wired together) and **`this`** / arrow functions (why React embraced arrow functions and function components).

## Concept: ES Modules

Each file is a module with its own scope. You explicitly share and consume values.

```js
// math.js
export function add(a, b) { return a + b }   // named export
export const PI = 3.14159
export default function multiply(a, b) { return a * b } // default export
```

```js
// main.js
import multiply, { add, PI } from './math.js'
import * as math from './math.js'   // import everything as a namespace
```

- **Named exports:** import by exact name in `{ }`. A file can have many.
- **Default export:** one per file; you name it whatever you like on import.
- React components use both styles — e.g. `import App from './App'` (default) and `import { useState } from 'react'` (named).

## Concept: `this` and arrow functions

`this` depends on **how a function is called**, which surprises people:

```js
const obj = {
  name: 'Ada',
  regular() { return this.name },       // `this` = obj when called as obj.regular()
  arrow: () => this,                     // arrow has NO own `this`; uses enclosing scope
}
```

- **Regular functions** get their own `this` based on the call site (can be `undefined` in modules/strict mode when detached).
- **Arrow functions** capture `this` from where they're defined — no rebinding needed.

This is a big reason React moved from class components (which juggled `this` binding) to **function components + hooks**: no more `this.handleClick = this.handleClick.bind(this)`.

## Run it

Create two files.

**`js/mathlib.mjs`** (complete TODOs):

```js
// TODO 1: named export `add(a, b)` that returns the sum
// TODO 2: named export a constant TAX = 0.1
// TODO 3: default export a function `format(n)` returning `$${n.toFixed(2)}`
```

**`js/use-math.mjs`**:

```js
// TODO 4: import the default as `format` and the named `add`, `TAX`
// import format, { add, TAX } from './mathlib.mjs'

const subtotal = add(20, 30)
const total = subtotal + subtotal * TAX
console.log('total:', format(total)) // expect $55.00

// --- this / arrow demo ---
const timer = {
  seconds: 0,
  // regular method: `this` is `timer` when called as timer.tickRegular()
  tickRegular() { this.seconds++; return this.seconds },
}
console.log(timer.tickRegular()) // 1

// TODO 5: create an object with a method that uses setTimeout.
// Use an ARROW callback inside so `this` still points to the object,
// and show that a REGULAR function callback would lose `this`.
```

Run: `node use-math.mjs`

## Your turn

1. Complete the module TODOs so `use-math.mjs` prints `total: $55.00`.
2. In TODO 5, prove to yourself that an arrow callback keeps `this` while a regular function callback does not.
3. Commit.

**Done looks like:** the two modules import/export cleanly, and you can explain why arrow functions dodge the `this` problem.

## The React payoff

- Every component file you write uses `import`/`export` exactly like this.
- Because you'll write **function components** with **arrow-function handlers**, you almost never deal with `this` in modern React — but when you meet an [Error Boundary](Error-Boundaries) (a class component), you'll understand the `this` and binding rules it uses.

---

You've got the JavaScript foundations. Now start React: [JSX: Describing UI](JSX-Describing-UI) →
