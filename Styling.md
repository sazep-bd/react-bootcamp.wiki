# Styling: Tailwind vs CSS Modules vs styled-components

> **Section 4 · Chapter 4**

There are several well-established ways to style React apps. None is "wrong" — they trade off between speed, scoping, and where the styles live.

## The contenders

| | **Tailwind CSS** | **CSS Modules** | **styled-components** |
|--|-----------------|-----------------|----------------------|
| Approach | Utility classes in JSX | Scoped `.module.css` files | CSS-in-JS components |
| Scoping | Global utilities, no clashes | Auto-scoped per file | Scoped per component |
| Learning curve | Learn the utility names | Plain CSS | Plain CSS + JS template literals |
| Runtime cost | None (build time) | None | Small runtime |
| Best when… | Fast iteration, design systems | You like plain CSS, want scoping | You want dynamic, prop-driven styles |

Sources: [Tailwind ↗](https://tailwindcss.com), [CSS Modules ↗](https://github.com/css-modules/css-modules), [styled-components ↗](https://styled-components.com). _Rephrased for compliance with licensing restrictions._

## Run it

```bash
npm create vite@latest 24-styling -- --template react
cd 24-styling && npm install && npm run dev
```

We'll style the same `Button` three ways.

---

## Option A — Tailwind CSS

```bash
npm install tailwindcss @tailwindcss/vite
```

Add the plugin in `vite.config.js`:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({ plugins: [react(), tailwindcss()] })
```

In `src/index.css` add:

```css
@import "tailwindcss";
```

Then style with utility classes:

```jsx
function Button({ children }) {
  // TODO 1: add Tailwind classes: padding, rounded, bg color, hover state, text color
  return <button className="">{children}</button>
}
```

> Tailwind's setup steps change across versions. If these don't match, follow the current [Tailwind + Vite guide ↗](https://tailwindcss.com/docs/installation/using-vite).

---

## Option B — CSS Modules (built into Vite, no install)

**`src/Button.module.css`**:

```css
.btn { padding: 8px 16px; border-radius: 6px; border: none; background: #4f46e5; color: white; cursor: pointer; }
.btn:hover { background: #4338ca; }
```

**`src/Button.jsx`**:

```jsx
import styles from './Button.module.css'

export default function Button({ children }) {
  // TODO 2: apply className={styles.btn}
  return <button>{children}</button>
}
```

Class names are hashed at build time, so `.btn` never collides with another file's `.btn`.

---

## Option C — styled-components

```bash
npm install styled-components
```

```jsx
import styled from 'styled-components'

// TODO 3: make the background depend on a prop, e.g. props.$primary
const StyledButton = styled.button`
  padding: 8px 16px;
  border-radius: 6px;
  border: none;
  color: white;
  background: ${(props) => (props.$primary ? '#4f46e5' : '#64748b')};
  cursor: pointer;
`

export default function App() {
  return (
    <>
      <StyledButton $primary>Primary</StyledButton>
      <StyledButton>Secondary</StyledButton>
    </>
  )
}
```

## Your turn

1. Complete at least **two** of the three options and render the buttons side by side.
2. In DevTools **Elements**, inspect how each generates classes (utilities vs hashed module vs generated component class).
3. Commit.

**Done looks like:** the same button styled two+ ways, and you can explain when you'd pick each.

## Recommendation

**Tailwind** is the most popular choice for new projects and pairs well with UI kits like shadcn/ui (next chapter). **CSS Modules** is a great zero-dependency option if you prefer plain CSS. **styled-components** shines when styles depend heavily on props.

---

Next: [Forms at Scale: React Hook Form vs Formik](Form-Libraries) →
