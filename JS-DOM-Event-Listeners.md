# DOM & Event Listeners

> **Section JS · Chapter 6**

Before React abstracts it away, you should see how the browser really handles events: `addEventListener`, the event object, **bubbling**, and **delegation**. React's `onClick` and synthetic events sit right on top of this.

## Concept

**Attach a listener:**

```js
const btn = document.querySelector('#save')
btn.addEventListener('click', (event) => {
  console.log('clicked', event.target)
})
```

- The handler receives an **event object**: `event.target` (what was clicked), `event.type`, `event.preventDefault()`, `event.stopPropagation()`.
- Remove with `removeEventListener` (needs the same function reference) — this is why cleanup in `useEffect` matters.

**Event bubbling** — an event fires on the target, then bubbles **up** through its ancestors. So a click on a button inside a `<div>` also triggers a click listener on the `<div>`.

**Event delegation** — instead of adding a listener to every child, add **one** listener to the parent and read `event.target`. Efficient for lists.

## Run it (in the browser Console)

This chapter is best in the browser. Create `js/dom.html` and open it directly in your browser (double-click the file), then use the Console.

```html
<!doctype html>
<html>
  <body>
    <button id="say">Say hi</button>

    <ul id="list">
      <li data-id="1">Item 1</li>
      <li data-id="2">Item 2</li>
      <li data-id="3">Item 3</li>
    </ul>

    <div id="outer" style="padding:20px;background:#eee">
      outer
      <button id="inner">inner</button>
    </div>

    <script>
      // A. Basic listener
      // TODO 1: add a click listener on #say that alerts or console.logs 'hi'
      document.querySelector('#say').addEventListener('click', () => {
        // ...
      })

      // B. Event delegation — ONE listener for the whole list
      // TODO 2: add a click listener on #list. Inside, if event.target is an <li>,
      // log its data-id: event.target.dataset.id
      document.querySelector('#list').addEventListener('click', (event) => {
        // if (event.target.tagName === 'LI') { ... }
      })

      // C. Bubbling & stopPropagation
      document.querySelector('#outer').addEventListener('click', () => console.log('outer clicked'))
      document.querySelector('#inner').addEventListener('click', (event) => {
        console.log('inner clicked')
        // TODO 3: call event.stopPropagation() and observe that 'outer clicked'
        // no longer logs when you click the inner button
      })
    </script>
  </body>
</html>
```

## Your turn

1. Open `dom.html` in the browser and complete the TODOs.
2. For delegation (B): click different list items and confirm one listener reports the right `data-id`. Notice you didn't attach three separate listeners.
3. For bubbling (C): click "inner" with and without `stopPropagation()` and watch whether "outer clicked" appears.
4. Commit.

**Done looks like:** one delegated listener handles all list items, and you can start/stop bubbling at will.

## How this maps to React

- `<button onClick={handler}>` is React's wrapper over `addEventListener`.
- React uses a **synthetic event** that mirrors the native event API (`e.target`, `e.preventDefault()`, `e.stopPropagation()`) — see [Handling Events](Handling-Events).
- React attaches listeners efficiently for you (a form of delegation under the hood), so you rarely call `addEventListener` directly — but when you *do* (e.g. listening to `window` in a [custom hook](Custom-Hooks)), you now know to remove it in cleanup.

---

Next: [Modules & `this`](JS-Modules-This) →
