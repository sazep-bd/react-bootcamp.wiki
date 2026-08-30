# JavaScript Foundations: How to Run the Code

> **Section JS · Chapter 1**

React is JavaScript. Before the React fundamentals, this short section covers the JavaScript that trips people up when they start React: functions & closures, arrays/objects, async, the **event loop**, and **DOM event listeners**. Every example runs on its own — no React, no build step.

## Two ways to run these examples

You don't need Vite for this section. Use whichever you like.

### 1. Node.js (terminal)

Create a file and run it:

```bash
# from your repo root, make a folder for this section
mkdir -p js && cd js

# put code in a .mjs file so you can use import/export and top-level await
node scratch.mjs
```

### 2. The browser Console

Open any page, press `F12` → **Console** tab, paste code, press Enter. Best for the DOM/event examples later in the section. (See [Browser & React DevTools](Browser-And-React-DevTools) for a refresher.)

## Copying the code fragments

Every code block below can be copied quickly:

- **On GitHub:** hover over any code block and click the **copy icon** in its top-right corner. GitHub adds this automatically to every fenced code block — no setup needed.
- **In VS Code / your editor:** the usual select + `Cmd/Ctrl+C`.
- **In the browser Console:** you can also copy a value at runtime with the built-in `copy()` helper, e.g. `copy(JSON.stringify(data))` puts it on your clipboard.

> Note: a custom in-page "copy" button that runs JavaScript will not work on github.com wikis, because GitHub strips scripts for security. GitHub's own per-block copy button covers this for you. If you later host this wiki with a static-site generator (Docsify, MkDocs, etc.), a scripted copy button can be added there.

## Run it

Make the section folder and a scratch file:

```bash
mkdir -p js && cd js
```

Create `js/scratch.mjs`:

```js
// TODO 1: log a greeting so you can confirm Node runs this file
// console.log('JS foundations ready')

// TODO 2: log the result of 2 ** 10 (exponentiation)
```

Run it:

```bash
node scratch.mjs
```

## Your turn

1. Complete the two TODOs and confirm the output in your terminal.
2. Paste the same two lines into the browser Console and confirm they run there too.
3. Commit:

```bash
git add js
git commit -m "chore(js): set up javascript foundations scratchpad"
```

**Done looks like:** the file runs in Node and prints your greeting and `1024`.

## What's in this section

- [Functions, Scope & Closures](JS-Functions-Scope-Closures)
- [Arrays, Objects & Destructuring](JS-Arrays-Objects-Destructuring)
- [Async: Callbacks, Promises, async/await](JS-Async)
- [The Event Loop](JS-Event-Loop)
- [DOM & Event Listeners](JS-DOM-Event-Listeners)
- [Modules & `this`](JS-Modules-This)

---

Next: [Functions, Scope & Closures](JS-Functions-Scope-Closures) →
