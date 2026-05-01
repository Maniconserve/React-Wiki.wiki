# useRef Hook

---

## What is useRef?

`useRef` returns a **mutable object** with a `.current` property. It has two main uses:

1. **Accessing a DOM element directly** — like `document.getElementById` but the React way
2. **Storing a value that persists across renders** without causing a re-render when it changes

```jsx
const ref = useRef(initialValue);
// ref.current → holds the value
```

> Unlike `useState`, updating `ref.current` does **not** trigger a re-render.

---

## 1. Single Ref — Accessing a DOM Element

Attach a ref to a JSX element using the `ref` attribute. After the component mounts, `ref.current` points to that real DOM element.

### Focus an input on button click

```jsx
import { useRef } from 'react';

function App() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus(); // directly calls DOM method
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Type here" />
      <button onClick={handleClick}>Focus Input</button>
    </div>
  );
}
```

`inputRef.current` is the actual `<input>` DOM element — you can call any native DOM method on it (`.focus()`, `.blur()`, `.scrollIntoView()`, `.click()` etc.).

---

### Other Common Single Ref Uses

#### Scroll to an element

```jsx
import { useRef } from 'react';

function App() {
  const sectionRef = useRef(null);

  function scrollToSection() {
    sectionRef.current.scrollIntoView({ behavior: 'smooth' });
  }

  return (
    <div>
      <button onClick={scrollToSection}>Jump to Section</button>

      <div style={{ height: '100vh' }} />  {/* spacer */}

      <section ref={sectionRef}>
        <h2>You scrolled here!</h2>
      </section>
    </div>
  );
}
```

#### Get input value without onChange (uncontrolled input)

```jsx
import { useRef } from 'react';

function Form() {
  const nameRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value); // read value only on submit
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} type="text" placeholder="Your name" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

> This is called an **uncontrolled input** — you read the value when you need it instead of tracking every keystroke with `onChange`.

---

## 2. Multiple Refs

### A. Multiple Individual Refs

If you have a known, fixed number of elements, just create a ref for each.

```jsx
import { useRef } from 'react';

function Form() {
  const nameRef     = useRef(null);
  const emailRef    = useRef(null);
  const passwordRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value);
    console.log(emailRef.current.value);
    console.log(passwordRef.current.value);
  }

  function focusEmail() {
    emailRef.current.focus();
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef}     type="text"     placeholder="Name" />
      <input ref={emailRef}    type="email"    placeholder="Email" />
      <input ref={passwordRef} type="password" placeholder="Password" />

      <button type="button" onClick={focusEmail}>Focus Email</button>
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

### B. Dynamic List of Refs (unknown count)

When you have a list of items generated from an array, use `useRef` to store an **array of refs**.

```jsx
import { useRef } from 'react';

const items = ['Section One', 'Section Two', 'Section Three'];

function App() {
  const sectionRefs = useRef([]); // stores an array of DOM elements

  function scrollTo(index) {
    sectionRefs.current[index].scrollIntoView({ behavior: 'smooth' });
  }

  return (
    <div>
      {/* Jump buttons */}
      {items.map((item, index) => (
        <button key={index} onClick={() => scrollTo(index)}>
          Jump to {item}
        </button>
      ))}

      {/* Sections */}
      {items.map((item, index) => (
        <section
          key={index}
          ref={el => (sectionRefs.current[index] = el)} // assign each element
          style={{ height: '100vh', padding: '40px' }}
        >
          <h2>{item}</h2>
        </section>
      ))}
    </div>
  );
}
```

`ref={el => (sectionRefs.current[index] = el)}` is a **callback ref** — React calls it with the DOM element when the component mounts and assigns it into the array at the right index.

---

## 3. Storing a Value Across Renders (No Re-render)

`useRef` can also store any value — not just DOM elements. The value persists across renders but changing it does NOT cause a re-render.

### Track how many times a component re-rendered

```jsx
import { useState, useRef, useEffect } from 'react';

function App() {
  const [count, setCount] = useState(0);
  const renderCount = useRef(0);

  useEffect(() => {
    renderCount.current += 1; // update ref — no re-render triggered
  });

  return (
    <div>
      <p>Count: {count}</p>
      <p>Component rendered: {renderCount.current} times</p>
      <button onClick={() => setCount(count + 1)}>Add</button>
    </div>
  );
}
```

### Store a previous value

```jsx
import { useState, useRef, useEffect } from 'react';

function App() {
  const [name, setName] = useState('');
  const prevName = useRef('');

  useEffect(() => {
    prevName.current = name; // save current name as previous after each render
  }, [name]);

  return (
    <div>
      <input value={name} onChange={e => setName(e.target.value)} placeholder="Type name" />
      <p>Current: {name}</p>
      <p>Previous: {prevName.current}</p>
    </div>
  );
}
```

### Store a timer ID

```jsx
import { useState, useRef } from 'react';

function Timer() {
  const [seconds, setSeconds] = useState(0);
  const timerRef = useRef(null); // store interval ID — not displayed, no need for state

  function start() {
    timerRef.current = setInterval(() => {
      setSeconds(prev => prev + 1);
    }, 1000);
  }

  function stop() {
    clearInterval(timerRef.current);
  }

  return (
    <div>
      <p>Seconds: {seconds}</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
    </div>
  );
}
```

The timer ID is stored in a ref because you need it to persist across renders but you never display it — there's no reason to put it in state.

---

## useState vs useRef

| | `useState` | `useRef` |
|---|---|---|
| Triggers re-render on change | ✅ Yes | ❌ No |
| Use for | Values shown in the UI | DOM access or hidden values |
| Access value | `value` directly | `ref.current` |
| Initial value | `useState(0)` | `useRef(0)` |

---

## Quick Reference

| Goal | Code |
|---|---|
| Create a ref | `const ref = useRef(null)` |
| Attach to element | `<input ref={ref} />` |
| Access DOM element | `ref.current.focus()` |
| Multiple fixed refs | One `useRef` per element |
| Dynamic list of refs | `useRef([])` + callback ref `ref={el => arr.current[i] = el}` |
| Store value (no re-render) | `ref.current = newValue` |

---