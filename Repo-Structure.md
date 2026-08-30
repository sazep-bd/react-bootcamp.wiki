# How the Example Repo Is Structured

> **Section 0 · Chapter 4**

Before diving into the fundamentals, let's agree on **how the single repository is laid out** so every chapter stays independently runnable.

## The layout

```
react-bootcamp/
├─ .gitignore              # shared, at the root
├─ README.md               # index of chapters
├─ 00-hello-react/         # Section 0
│  ├─ package.json         # each chapter is its OWN Vite app
│  ├─ index.html
│  └─ src/
├─ 01-jsx/
├─ 02-components/
├─ 03-props/
├─ 04-state/
├─ ...
├─ 20-routing/             # Section 4 (external libraries)
├─ 21-data-fetching/
└─ 99-capstone/            # Section 5
```

### The rules

1. **One folder per chapter.** The number prefix keeps them ordered and gives each a stable name.
2. **Each folder is its own app** with its own `package.json` and `node_modules/`. You `cd` into it and run `npm install` + `npm run dev`.
3. **The root only holds shared things**: `.gitignore`, `README.md`, and later optional shared config.
4. **`node_modules/` is never committed** — it's rebuilt from `package.json` with `npm install`.

> This is a "loose" monorepo: simple, no special tooling. When you're comfortable you could adopt npm/pnpm workspaces, but that's optional and not required for this bootcamp.

## Naming convention for this wiki

Each chapter tells you the folder to create, always `NN-topic`:

| Chapter | Folder |
|--------|--------|
| JSX | `01-jsx` |
| Components | `02-components` |
| Props | `03-props` |
| State & useState | `04-state` |
| … | … |
| Routing | `20-routing` |
| Capstone | `99-capstone` |

You don't have to memorize these — each chapter's **Run it** block gives you the exact command.

## The universal "start a chapter" recipe

Every fundamentals chapter starts the same way. Keep this handy:

```bash
# from the repo root
npm create vite@latest NN-topic -- --template react
cd NN-topic
npm install
npm run dev
```

Then replace `src/App.jsx` with the chapter's boilerplate and complete the TODOs.

## Update your README as you go

Each time you finish a chapter, add a line to the root `README.md`:

```markdown
## Chapters
- [x] 00-hello-react — first Vite app
- [x] 01-jsx — JSX basics
- [ ] 02-components — ...
```

## Your turn

1. Confirm your repo root has `.gitignore` and `README.md`.
2. Confirm `00-hello-react/` exists and runs.
3. Add the `00-hello-react` line to your README and commit.

**Done looks like:** running `ls` at the root shows `00-hello-react/`, `.gitignore`, and `README.md`.

---

You're set up. Next, a quick JavaScript refresher before React: [JavaScript Foundations: How to Run the Code](JS-Foundations-Overview) →
