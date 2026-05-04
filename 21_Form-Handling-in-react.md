There are two ways to handle forms in React — manually using `useState` / `useRef`, or using a library like **Formik** that handles everything for you.
 
---
 
## Way 1 — Manual Form Handling (useState + useRef)
 
One input is **controlled** (email uses `useState`), the other is **uncontrolled** (password uses `useRef`). Validation and error state are handled manually.
 
```jsx
import { useState, useRef } from 'react';
 
function App() {
  const [email, setEmail] = useState("");
  const password = useRef("");
  const [errors, setErrors] = useState({
    email: "",
    password: ""
  });
 
  function handleSubmit() {
    if (email === "" || password.current.value === "") {
      setErrors({
        email: "Email is required",
        password: "Password is required"
      });
    }
  }
 
  return (
    <div className="login-container">
      <div className="login-box">
        <h2>Login Form</h2>
 
        <div className="input-group">
          <input
            type="email"
            placeholder="Email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
          />
          {errors.email && <span>{errors.email}</span>}
        </div>
 
        <div className="input-group">
          <input type="password" placeholder="Password" ref={password} />
          {errors.password && <span>{errors.password}</span>}
        </div>
 
        <button
          className="login-button"
          onClick={() => {
            handleSubmit();
            console.log("Email:", email, "Password:", password.current.value);
          }}
        >
          Login
        </button>
      </div>
    </div>
  );
}
```
 
### How it works
 
| Part | What it does |
|---|---|
| `useState("")` for email | Tracks email value — re-renders on every keystroke |
| `useRef("")` for password | Reads password value only when needed — no re-render |
| `errors` state | Holds error messages for each field |
| `handleSubmit()` | Manually checks if fields are empty and sets errors |
| `{errors.email && <span>}` | Shows error only if the message is not empty |
 
### Limitations
- You write all validation logic yourself
- You manage `errors`, `values`, and `touched` state manually
- Gets messy and repetitive with more fields
---
 
## Way 2 — Formik
 
**Formik** is a library that handles form state, validation, and submission for you. Less code, cleaner logic.
 
### Install
 
```bash
npm install formik
```
 
```jsx
import { useFormik } from 'formik';
 
function App() {
  const formik = useFormik({
    initialValues: {
      email: "",
      password: ""
    },
    onSubmit: values => {
      console.log(values);
    },
    validateOnChange: false,
    validateOnBlur: false,
    validate: values => {
      const errors = {};
      if (!values.email)    errors.email    = "Email is required";
      if (!values.password) errors.password = "Password is required";
      return errors;
    }
  });
 
  return (
    <div className="login-container">
      <h2>Login Form</h2>
 
      <div className="input-group">
        <input
          type="email"
          name="email"
          placeholder="Email"
          value={formik.values.email}
          onChange={formik.handleChange}
          onBlur={formik.handleBlur}
        />
        {formik.errors.email && <div>{formik.errors.email}</div>}
      </div>
 
      <div className="input-group">
        <input
          type="password"
          name="password"
          placeholder="Password"
          value={formik.values.password}
          onChange={formik.handleChange}
          onBlur={formik.handleBlur}
        />
        {formik.errors.password && <div>{formik.errors.password}</div>}
      </div>
 
      <button className="login-button" onClick={formik.handleSubmit}>
        Login
      </button>
    </div>
  );
}
```
 
### How it works
 
| Part | What it does |
|---|---|
| `initialValues` | Starting values for every field |
| `onSubmit` | Runs when form is submitted and validation passes |
| `validate` | Your validation function — return an errors object |
| `validateOnChange: false` | Don't validate on every keystroke |
| `validateOnBlur: false` | Don't validate when input loses focus |
| `formik.values.email` | Current value of the email field |
| `formik.handleChange` | Formik's onChange — updates values automatically using `name` attribute |
| `formik.handleBlur` | Tracks which fields the user has touched |
| `formik.errors.email` | Error message for email (if any) |
| `formik.handleSubmit` | Runs validate first, then onSubmit if no errors |
 
> The `name` attribute on each input must match the key in `initialValues` — that is how Formik knows which field to update.
 
---
 
## Side by Side
 
| | Manual | Formik |
|---|---|---|
| Values | `useState` per field | `formik.values` |
| onChange | Write for every input | `formik.handleChange` (reused) |
| Validation | Write manually in a function | `validate` function in config |
| Errors | `useState` for errors object | `formik.errors` |
| Submit | Call your own function | `formik.handleSubmit` |
| Code length | More | Less |
| Good for | Simple 1-2 field forms | Larger forms with many fields |
 
---
 
## Quick Reference — Formik
 
| Property | Purpose |
|---|---|
| `initialValues` | Default values for all fields |
| `validate` | Returns errors object — empty means valid |
| `onSubmit` | Called only when form is valid |
| `formik.values` | Current values of all fields |
| `formik.errors` | Current errors for all fields |
| `formik.handleChange` | Attach to `onChange` |
| `formik.handleBlur` | Attach to `onBlur` |
| `formik.handleSubmit` | Attach to button `onClick` or form `onSubmit` |
 
---
