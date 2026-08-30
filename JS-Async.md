# Async: Callbacks, Promises, async/await

> **Section JS · Chapter 4**

Fetching data is asynchronous. Understanding promises and `async/await` is a prerequisite for the [Data Fetching](Data-Fetching) chapter and for `useEffect`.

## Concept

JavaScript is **single-threaded** but non-blocking: slow work (network, timers) runs in the background and notifies you later.

**Callbacks** — the old way (leads to nesting / "callback hell"):

```js
setTimeout(() => console.log('after 1s'), 1000)
```

**Promises** — an object representing a future value (`pending` → `fulfilled`/`rejected`):

```js
fetch('/api/users')
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error(err))
```

**async/await** — syntactic sugar over promises; reads top-to-bottom:

```js
async function load() {
  try {
    const res = await fetch('/api/users')
    const data = await res.json()
    return data
  } catch (err) {
    console.error(err)
  }
}
```

- `await` pauses inside the `async` function until the promise settles.
- An `async` function always returns a promise.
- Use `try/catch` for errors with `await`; use `.catch()` with `.then()`.

## Run it

Create `js/async.mjs`:

```js
// a helper that resolves after `ms` with a value
const wait = (ms, value) => new Promise((resolve) => setTimeout(() => resolve(value), ms))

// a helper that rejects, to practice error handling
const fail = (ms, msg) => new Promise((_, reject) => setTimeout(() => reject(new Error(msg)), ms))

async function main() {
  // TODO 1: await wait(300, 'first') and log it

  // TODO 2: run TWO waits IN PARALLEL with Promise.all and log both results
  // const [a, b] = await Promise.all([wait(300, 'A'), wait(300, 'B')])
  // (parallel ~300ms total, not 600ms)

  // TODO 3: wrap `await fail(200, 'boom')` in try/catch and log the caught message
}

main()
```

Run: `node async.mjs`

Notice: doing the two waits with `Promise.all` finishes in ~300ms total, while awaiting them one-by-one would take ~600ms. That difference matters when you fetch multiple resources.

## Your turn

1. Complete the TODOs.
2. Change TODO 2 to run the two waits **sequentially** (two separate `await`s) and observe it takes roughly twice as long.
3. Make `fail` reject and confirm your `try/catch` handles it without crashing the program.
4. Commit.

**Done looks like:** you can await a value, run promises in parallel, and catch a rejected promise.

## The React connection

In `useEffect`, you'll call an async function and set state when it resolves:

```js
useEffect(() => {
  let cancelled = false
  async function run() {
    const data = await fetchUsers()
    if (!cancelled) setUsers(data)   // guard against setting state after unmount
  }
  run()
  return () => { cancelled = true }  // cleanup
}, [])
```

Later, [TanStack Query](Data-Fetching) handles all of this for you — but you should understand what it's doing.

---

Next: [The Event Loop](JS-Event-Loop) →
