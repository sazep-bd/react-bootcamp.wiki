# The Browser DevTools & React DevTools

> **Section 0 · Chapter 3**

React runs **in the browser**. To make your code's behavior *visible* — what rendered, what state a component holds, what re-rendered and why — you use two tools: the browser's built-in **DevTools** and the **React Developer Tools** extension. This chapter is the one you'll come back to whenever something "doesn't work."

## The browser DevTools

Open them:

- **Chrome / Edge / Brave:** `F12` or `Cmd/Ctrl + Shift + I`
- **Firefox:** `F12`
- **Safari:** enable *Develop* menu in Settings → Advanced, then `Cmd + Option + I`

The panels you'll use most:

| Panel | Use it to… |
|-------|-----------|
| **Console** | See `console.log` output and read errors. **Always read the first error.** |
| **Elements** | Inspect the real DOM React produced. |
| **Network** | Watch API/data requests (Section 4). |
| **Sources** | Set breakpoints and step through JS. |

### Make execution visible with `console.log`

The simplest debugging tool. Add logs to see values and confirm code ran:

```jsx
function App() {
  const items = ['a', 'b', 'c']
  console.log('App rendered, items =', items) // shows in Console
  return <ul>{items.map((i) => <li key={i}>{i}</li>)}</ul>
}
```

Handy variants:

```js
console.table(users)          // arrays/objects as a table
console.warn('heads up')      // yellow
console.error('broken')       // red + stack trace
console.count('render')       // how many times this line ran
```

## React Developer Tools (the important one)

Install the extension:

- [Chrome Web Store ↗](https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox Add-ons ↗](https://addons.mozilla.org/firefox/addon/react-devtools/)

Once installed, your DevTools get two new tabs while a React page is open:

### ⚛️ Components tab

- See your **component tree** (App → Header → Nav → …), exactly as you wrote it.
- Click a component to inspect its **props**, **state**, and **hooks** live.
- Edit a prop or state value inline and watch the UI update — great for experimenting.
- Use the eyedropper/inspect button to click an element on the page and jump to its component.

### ⚛️ Profiler tab

- Click **record**, interact with your app, then stop.
- See which components re-rendered and how long each render took.
- Answers the question *"why is this slow / why did this re-render?"* — you'll use it in the [Performance](Performance) chapter.

## Run it

Reuse `00-hello-react` from the previous chapter (`npm run dev`), then:

Edit `src/App.jsx`:

```jsx
import './App.css'

function App() {
  // TODO 1: log a message so you can confirm this component rendered
  // console.log(...)

  const debugInfo = { chapter: 'DevTools', framework: 'React' }

  // TODO 2: use console.table to print debugInfo

  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>DevTools Practice</h1>
      <p>Open the Console and the ⚛️ Components tab.</p>
    </main>
  )
}

export default App
```

## Your turn

1. Complete TODO 1 and 2, save, and confirm both appear in the **Console**.
2. Open the **⚛️ Components** tab and select `App`. Confirm you can see it in the tree.
3. In the Components tab, find the `debugInfo`-related render and confirm the values.
4. Trigger an intentional error (e.g. call `undefinedThing()`), read the **first** red error line, then remove it.

**Done looks like:** you can open the Console, read an error, and locate `App` in the React Components tree without help.

## Why this matters

For the rest of the bootcamp, whenever a chapter says *"verify in DevTools"*, you'll use exactly these skills: log to the Console, inspect the component's state/props in the Components tab, and profile renders when performance matters.

---

Next: [How the Example Repo Is Structured](Repo-Structure) →
