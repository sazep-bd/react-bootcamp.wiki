# Forms at Scale: React Hook Form vs Formik

> **Section 4 · Chapter 5**

In [Forms & Controlled Inputs](Forms-And-Controlled-Inputs) you built a form by hand. That's fine for small forms, but large forms with validation, nested fields, and performance concerns benefit from a library. Pair either with a schema validator like **[Zod](https://zod.dev)** or **[Yup](https://github.com/jquense/yup)**.

## The contenders

| | **React Hook Form** | **Formik** |
|--|--------------------|-----------|
| Approach | Uncontrolled inputs + refs (fewer re-renders) | Controlled inputs, state-driven |
| Performance | Excellent (minimal re-renders) | Fine for small/medium forms |
| API | `register`, `handleSubmit`, `useForm` | `<Formik>`, `<Field>`, render props/hooks |
| Momentum | The current popular default | Mature, still widely used |
| Validation | Zod/Yup via resolvers | Yup built-in, Zod possible |

Sources: [React Hook Form ↗](https://react-hook-form.com), [Formik ↗](https://formik.org). _Rephrased for compliance with licensing restrictions._

## Run it

```bash
npm create vite@latest 25-form-libraries -- --template react
cd 25-form-libraries && npm install && npm run dev
```

---

## Option A — React Hook Form (+ Zod)

```bash
npm install react-hook-form zod @hookform/resolvers
```

**`src/App.jsx`**:

```jsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email('Invalid email'),
  // TODO 1: add password: z.string().min(8, 'Min 8 chars')
})

export default function App() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm({
    resolver: zodResolver(schema),
  })

  function onSubmit(data) {
    // TODO 2: log the validated data (in a real app you'd send it to an API)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} style={{ padding: '2rem', fontFamily: 'system-ui', maxWidth: 320 }}>
      {/* TODO 3: spread {...register('email')} onto this input */}
      <input placeholder="Email" />
      {errors.email && <p style={{ color: 'crimson' }}>{errors.email.message}</p>}

      {/* TODO 4: add a password input registered with {...register('password')} + its error */}

      <button disabled={isSubmitting}>Submit</button>
    </form>
  )
}
```

Notice: no `value`/`onChange` per field, and typing doesn't re-render the whole form. `register` wires inputs via refs.

---

## Option B — Formik (+ Yup)

```bash
npm install formik yup
```

```jsx
import { Formik, Form, Field, ErrorMessage } from 'formik'
import * as Yup from 'yup'

const schema = Yup.object({
  email: Yup.string().email('Invalid').required('Required'),
  // TODO 5: password min 8, required
})

export default function App() {
  return (
    <Formik
      initialValues={{ email: '', password: '' }}
      validationSchema={schema}
      onSubmit={(values) => console.log(values)}
    >
      <Form style={{ padding: '2rem', fontFamily: 'system-ui', maxWidth: 320 }}>
        <Field name="email" placeholder="Email" />
        <ErrorMessage name="email" component="p" />
        {/* TODO 6: add a password Field + ErrorMessage */}
        <button type="submit">Submit</button>
      </Form>
    </Formik>
  )
}
```

## Your turn

1. Complete Option A fully: invalid email/short password show messages; valid data logs on submit.
2. Do Option B in the same folder as `AppFormik.jsx` and compare the developer experience.
3. Watch re-renders in the Profiler while typing — React Hook Form re-renders less.
4. Commit.

**Done looks like:** a validated login form built two ways, each blocking submission until valid.

## Recommendation

**React Hook Form + Zod** is the common modern default (great performance, TypeScript-friendly schemas). **Formik + Yup** remains a solid, mature choice, especially in existing codebases.

---

Next: [UI Component Kits: MUI vs Chakra vs shadcn/ui](UI-Kits) →
