# The Event Loop

> **Section JS · Chapter 5**

The **event loop** is the mechanism that lets single-threaded JavaScript handle timers, events, and promises without blocking. Understanding it explains *why* your code runs in a surprising order — and why React batches updates and effects run "later."

## Concept

Key pieces:

- **Call stack** — where functions execute, one at a time (synchronous code).
- **Web/Node APIs** — timers, network, DOM events run *outside* the stack.
- **Task queue (macrotasks)** — callbacks from `setTimeout`, DOM events, etc.
- **Microtask queue** — promise callbacks (`.then`, `await` continuations) and `queueMicrotask`.

**The loop's rule:** run all synchronous code (empty the call stack). Then, repeatedly: drain **all microtasks**, then take **one macrotask**, repeat.

The critical takeaway: **microtasks (promises) run before the next macrotask (setTimeout)**, even a `setTimeout(fn, 0)`.

```
sync code  →  ALL microtasks  →  one macrotask  →  ALL microtasks  →  one macrotask ...
```

## Run it — predict the order first!

Create `js/event-loop.mjs`. **Before running, write down the order you expect:**

```js
console.log('1: sync start')

setTimeout(() => console.log('2: setTimeout (macrotask)'), 0)

Promise.resolve().then(() => console.log('3: promise (microtask)'))

queueMicrotask(() => console.log('4: queueMicrotask (microtask)'))

console.log('5: sync end')

// TODO 1: predict the printed order, THEN run `node event-loop.mjs` to check.
```

<details>
<summary>Answer (open after you've guessed)</summary>

```
1: sync start
5: sync end
3: promise (microtask)
4: queueMicrotask (microtask)
2: setTimeout (macrotask)
```

Sync code runs first (1, 5). Then the microtask queue drains (3, 4). Only then does the single macrotask run (2).
</details>

### A trickier one

Add this to a new file `js/event-loop-2.mjs`:

```js
console.log('A')
setTimeout(() => console.log('B'), 0)
Promise.resolve().then(() => {
  console.log('C')
  // a promise callback scheduling another microtask — it runs before B!
  Promise.resolve().then(() => console.log('D'))
})
console.log('E')

// TODO 2: predict the order. (Hint: microtasks that schedule microtasks still
// finish before the next macrotask.)
```

## Your turn

1. Predict, then run both files. Match the actual output to the rule above.
2. Change the `setTimeout` delay to `100` and confirm the *relative* order of B vs C/D does not change (macrotasks always wait behind microtasks).
3. Add an `async function` with an `await` and observe that code after `await` behaves like a microtask.
4. Commit.

**Done looks like:** you can correctly predict sync → microtasks → macrotask ordering and explain why `Promise.then` beats `setTimeout(…, 0)`.

## Why React developers care

- **`useEffect` runs after paint**, not synchronously during render — it's scheduled, similar to how the loop defers work. That's why you read the DOM in an effect, not during render.
- **State updates are batched**: multiple `setState` calls in the same event handler are applied together before the next render, rather than re-rendering on each call.
- Understanding "later" vs "now" prevents a whole class of bugs where you expect a value immediately after setting it.

---

Next: [DOM & Event Listeners](JS-DOM-Event-Listeners) →
