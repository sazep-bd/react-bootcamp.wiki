# React in Context: Other UI Libraries

> **Section 4 · Chapter 9**

React is *a* way to build UIs, not the only way. Understanding the alternatives sharpens your grasp of React's tradeoffs and makes you a better engineer — the concepts (components, reactivity, one-way data flow) transfer, only the mechanics differ. This is an orientation chapter: you won't build a full app in each, but you'll write enough to feel the difference.

## The one idea that separates them: reactivity

The biggest 2026 storyline in front-end is **how a framework knows what to update when state changes**:

- **Coarse-grained (React):** when state changes, React **re-runs the component function** and diffs a **[Virtual DOM](DOM-And-Virtual-DOM)** to find what actually changed.
- **Fine-grained (Signals / Runes / Compiler):** the framework **tracks exactly which values a piece of UI depends on** and updates only those DOM nodes — no component re-run, often no virtual DOM at all.

The industry has largely converged on fine-grained reactivity as the performance direction; several frameworks now compile away or bypass the virtual DOM. _Rephrased for compliance with licensing restrictions._ Sources: [openreplay comparison ↗](https://blog.openreplay.com/reactivity-react-vue-angular-svelte/), [Svelte docs ↗](https://svelte.dev/docs), [SolidJS ↗](https://www.solidjs.com), [Vue ↗](https://vuejs.org), [Angular ↗](https://angular.dev).

Keep that spectrum in mind as you skim each option.

## The contenders

| | **React** | **Vue** | **Svelte** | **Angular** | **SolidJS** | **Web Components** |
|--|-----------|---------|-----------|-------------|-------------|--------------------|
| Model | Components + VDOM | Components, reactive | Compiler | Full framework | Signals, no VDOM | Browser-native |
| Reactivity | Coarse (re-render + diff) | Fine-grained | Fine-grained (compiled) | Signals (modern) | Fine-grained signals | Manual / your choice |
| Language | JSX | SFC templates (`.vue`) | `.svelte` files | TypeScript + decorators | JSX-like | HTML + JS |
| Ships a runtime | Yes | Yes | Minimal (compiled) | Yes (larger) | Tiny | None (native) |
| Feel | Explicit, JS-centric | Approachable, batteries | Least boilerplate | Opinionated, enterprise | React-like, faster | Framework-agnostic |

## A counter in each (read, don't memorize)

Seeing "the same counter" across frameworks makes the differences concrete.

**React** — re-runs the function on every state change:

```jsx
import { useState } from 'react'
function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

**Vue** (Composition API) — `ref` is reactive; the template updates the exact binding:

```vue
<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>
<template>
  <button @click="count++">{{ count }}</button>
</template>
```

**Svelte 5** (runes) — `$state` is a compiler instruction; no re-render, no VDOM:

```svelte
<script>
  let count = $state(0)
</script>
<button onclick={() => count++}>{count}</button>
```

**SolidJS** — looks like React but `count` is a **signal** (a getter); the component body runs **once**:

```jsx
import { createSignal } from 'solid-js'
function Counter() {
  const [count, setCount] = createSignal(0)
  return <button onClick={() => setCount(count() + 1)}>{count()}</button>
}
```

**Angular** (modern signals):

```ts
@Component({
  selector: 'app-counter',
  template: `<button (click)="count.set(count() + 1)">{{ count() }}</button>`,
})
export class Counter {
  count = signal(0)
}
```

**Web Components** (browser-native, no framework):

```js
class MyCounter extends HTMLElement {
  #count = 0
  connectedCallback() {
    this.render()
    this.addEventListener('click', () => { this.#count++; this.render() })
  }
  render() { this.innerHTML = `<button>${this.#count}</button>` }
}
customElements.define('my-counter', MyCounter)
```

Notice the recurring themes: they all have **components**, **state**, and **event handling** — but React re-runs the whole function while Svelte/Solid/Angular-signals surgically update one value.

## Run it (optional, ~10 min)

Scaffold two alternatives next to your React work and build the counter:

```bash
# Vue
npm create vue@latest 35-vue-counter

# Svelte
npm create svelte@latest 35-svelte-counter   # or: npm create vite@latest -- --template svelte

# SolidJS
npm create vite@latest 35-solid-counter -- --template solid
```

**TODO:** implement the counter above in **one** non-React framework and note (a) how you declare state and (b) whether the whole component re-runs on update. A `console.log` in the component body is the fastest way to see React re-running vs Solid/Svelte running once.

## When you might reach past React

- **Vue** — gentle learning curve, excellent docs, great for teams that like templates; strong in Asia and among designers-who-code.
- **Svelte** — least boilerplate, tiny bundles, compiler does the work; loved for small-to-medium apps and content sites.
- **Angular** — batteries-included (router, forms, DI, HTTP) and TypeScript-first; common in large enterprises that want one prescribed way.
- **SolidJS** — React-like ergonomics with signal performance; appealing if you like JSX but want fine-grained updates.
- **Web Components** — when you need framework-agnostic, reusable elements (design systems shared across React/Vue/Angular apps).

## Why React still dominates

- Largest ecosystem, job market, and hiring pool.
- Massive library support (everything in [Section 4](Routing) and beyond).
- React Native for mobile with shared concepts.
- "Just JavaScript" mental model and enormous community knowledge.

React is also **adopting** ideas from this wave — the React Compiler automates memoization so you hand-write fewer `useMemo`/`useCallback` ([Performance](Performance)), narrowing the gap with fine-grained frameworks.

## Your turn

1. Read the counter in each framework and identify, for each, **where the state lives** and **what re-runs on update**.
2. Optionally scaffold one alternative and build the counter; add a `console.log` in the component body and compare re-run behavior to React.
3. Write two sentences in your repo README: when you'd pick React, and when you might pick an alternative.

**Done looks like:** you can explain the coarse- vs fine-grained reactivity split and name a concrete reason to choose (or not choose) React for a given project.

## Takeaway

The component mental model you learned here is portable. If you understand React's props, state, one-way data flow, and the [Virtual DOM](DOM-And-Virtual-DOM), you can pick up any of these in days — the differences are mostly in *how updates are tracked*, not in *what a component is*.

---

Next: [Build a Full Application](Capstone-Full-Application) →
