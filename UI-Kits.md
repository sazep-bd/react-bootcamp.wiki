# UI Component Kits: MUI vs Chakra vs shadcn/ui

> **Section 4 · Chapter 6**

Rather than building buttons, modals, and menus from scratch, most teams use a component library. They provide accessible, polished components out of the box so you focus on your app.

## The contenders

| | **MUI (Material UI)** | **Chakra UI** | **shadcn/ui** |
|--|----------------------|---------------|---------------|
| Style | Google Material Design | Clean, themeable | Unstyled primitives you own |
| Distribution | npm package | npm package | Copy components into your repo |
| Customization | Theme + `sx` prop | Style props + theme | Full control (it's your code) |
| Under the hood | Emotion | Emotion | Radix UI + Tailwind |
| Best when… | You like Material, want batteries included | You want ergonomic props + theming | You want full ownership + Tailwind |

Sources: [MUI ↗](https://mui.com), [Chakra UI ↗](https://chakra-ui.com), [shadcn/ui ↗](https://ui.shadcn.com). _Rephrased for compliance with licensing restrictions._

A key distinction: MUI and Chakra are **dependencies** you install and theme. **shadcn/ui** is not a dependency — you run a CLI that **copies component source into your project**, so you own and edit it. It builds on [Radix UI](https://www.radix-ui.com) primitives and Tailwind.

## Run it

```bash
npm create vite@latest 26-ui-kits -- --template react
cd 26-ui-kits && npm install && npm run dev
```

---

## Option A — MUI

```bash
npm install @mui/material @emotion/react @emotion/styled
```

```jsx
import { Button, TextField, Card, CardContent, Typography } from '@mui/material'

export default function App() {
  return (
    <Card sx={{ maxWidth: 360, m: 4 }}>
      <CardContent>
        <Typography variant="h5">Sign in</Typography>
        {/* TODO 1: add a <TextField label="Email" fullWidth /> */}
        {/* TODO 2: add a contained <Button variant="contained">Submit</Button> */}
      </CardContent>
    </Card>
  )
}
```

---

## Option B — Chakra UI

```bash
npm install @chakra-ui/react @emotion/react
```

Wrap the app in the provider (per the current [Chakra install guide ↗](https://chakra-ui.com/docs/get-started/installation)), then:

```jsx
import { Box, Button, Input, Heading, Stack } from '@chakra-ui/react'

export default function App() {
  return (
    <Box maxW="360px" m={8}>
      <Heading size="md">Sign in</Heading>
      <Stack mt={4}>
        {/* TODO 3: add an <Input placeholder="Email" /> */}
        {/* TODO 4: add a <Button colorScheme="purple">Submit</Button> */}
      </Stack>
    </Box>
  )
}
```

---

## Option C — shadcn/ui (you own the code)

Requires Tailwind (see [Styling](Styling)). Then initialize and add components:

```bash
npx shadcn@latest init
npx shadcn@latest add button input card
```

This drops editable source files into `src/components/ui/`. Import and use them like your own:

```jsx
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'

export default function App() {
  return (
    <div className="max-w-sm m-8 space-y-4">
      <Input placeholder="Email" />
      {/* TODO 5: render a <Button>Submit</Button> */}
    </div>
  )
}
```

> Because the component is now *your* file, you can open `src/components/ui/button.jsx` and change it directly.

## Your turn

1. Build the same "Sign in" card with at least **one** of these kits (two if you want to compare).
2. For shadcn/ui, open the generated `button` file and tweak a style to prove you own it.
3. Commit.

**Done looks like:** an accessible, styled sign-in card built from a component kit rather than raw HTML.

## Recommendation

- **MUI** — mature, huge component set, Material look.
- **Chakra** — pleasant prop-based styling and theming.
- **shadcn/ui** — maximum control and no lock-in, if you're already using Tailwind.

Accessibility note: these kits handle a lot of ARIA/keyboard behavior for you, but always verify with keyboard navigation and a screen reader. Full WCAG compliance requires manual testing and expert review.

---

Next: [Testing: Vitest & React Testing Library vs Jest](Testing) →
