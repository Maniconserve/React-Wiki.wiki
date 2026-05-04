<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h2>What is a Hook?</h2>
<p>A hook is just a normal JavaScript function that uses <code>useState</code>, <code>useEffect</code>, or other React hooks inside it.</p>
<p>React's built-in hooks — <code>useState</code>, <code>useEffect</code>, <code>useRef</code> — are all just functions. A <strong>custom hook</strong> is your own function that does the same thing — uses those built-in hooks to package logic you want to reuse.</p>
<hr>
<h2>Naming Rule — <code>use</code> prefix (lowercase)</h2>

Starts with | React treats it as
-- | --
use lowercase — e.g. useFetch | ✅ Hook
Capital letter — e.g. GetApiData, FetchData | ❌ Component


<hr>
<h2>File Structure</h2>
<pre><code>src/
  hooks/
    useFetch.js       ← custom hook
  App.js              ← uses the hook
</code></pre>
<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/useeffect.md">useEffect</a> · <a href="https://claude.ai/chat/state-complete.md">State — Complete Guide</a></em></p></body></html><!--EndFragment-->
</body>
</html># Custom Hooks

---

## What is a Hook?

A hook is just a normal JavaScript function that uses `useState`, `useEffect`, or other React hooks inside it.

React's built-in hooks — `useState`, `useEffect`, `useRef` — are all just functions. A **custom hook** is your own function that does the same thing — uses those built-in hooks to package logic you want to reuse.

---

## Naming Rule — `use` prefix (lowercase)

| Starts with | React treats it as |
|---|---|
| `use` lowercase — e.g. `useFetch` | ✅ Hook |
| Capital letter — e.g. `GetApiData`, `FetchData` | ❌ Component |

The name **must start with `use` in lowercase**. That is how React identifies it as a hook and can check that you are not breaking hook rules.

`GetApiData` in your code works but it is named like a component, not a hook. The correct name would be `useGetApiData` or simply `useFetch`.

---

## The Problem — Fetching Data Without a Custom Hook

Without a custom hook, you write all the fetch logic directly inside your component. If you need to fetch data in multiple components, you copy-paste the same `useState` + `useEffect` logic everywhere.

```jsx
// App.js — fetch logic lives directly in the component
import { useState, useEffect } from 'react';

function App() {
  const [data, setData] = useState([]);

  useEffect(() => {
    fetch('https://fakestoreapi.com/products')
      .then(res => res.json())
      .then(result => setData(result));
  }, []);

  return (
    <div>
      <h1>Fetch Data</h1>
      {data.map((item) => (
        <div key={item.id}>
          <h2>{item.title}</h2>
          <p>{item.description}</p>
          <p>{item.price}</p>
          <img src={item.image} alt={item.title} />
        </div>
      ))}
    </div>
  );
}

export default App;
```

This works, but:
- The component is doing two jobs — **fetching data** and **displaying it**
- If another component also needs to fetch data, you copy-paste all of it again
- Hard to maintain — any change to fetch logic means updating every component

---

## The Solution — Extract into a Custom Hook

Move the fetch logic into its own function (a custom hook) and let the component just call it and use the result.

---

### Step 1 — Create the Custom Hook

```jsx
// utils.js
import { useState, useEffect } from 'react';

function GetApiData(url) {
  const [data, setData] = useState([]);

  useEffect(() => {
    getData();
  }, []);

  async function getData() {
    var result = await fetch(url);
    var data = await result.json();
    setData(data);
    console.log(data);
  }

  return data; // return the data so the component can use it
}

export default GetApiData;
```

> ⚠️ Note — this works, but the function name `GetApiData` does not start with `use`. React convention requires hook names to start with `use` (e.g. `useFetch` or `useApiData`). This lets React validate hook rules and makes it clear to other developers that this function uses hooks inside.

---

### Step 2 — Use it in the Component

```jsx
// App.js
import logo from './logo.svg';
import './App.css';
import GetApiData from './utils';

function App() {
  const data = GetApiData('https://fakestoreapi.com/products');

  return (
    <div>
      <h1>fetch data</h1>
      {data.map((item) => (
        <div key={item.id}>
          <h2>{item.title}</h2>
          <p>{item.description}</p>
          <p>{item.price}</p>
          <img src={item.image} alt={item.title} />
        </div>
      ))}
    </div>
  );
}

export default App;
```

The component no longer cares about *how* the data is fetched — it just calls `GetApiData(url)` and gets back the data. Clean and simple.

---

## Side by Side

```
WITHOUT custom hook                 WITH custom hook
──────────────────────────────────  ──────────────────────────────────
App.js                              utils.js
  ├── useState([])                    ├── useState([])
  ├── useEffect → fetch               ├── useEffect → fetch
  └── JSX to display                  └── return data

                                    App.js
                                      ├── GetApiData(url) ← one line
                                      └── JSX to display
```

---

## How the Code Works — Step by Step

```jsx
function GetApiData(url) {
    const [data, setData] = useState([]);   // 1. start with empty array

    useEffect(() => {
        getData();                          // 3. call getData when component mounts
    }, []);                                 //    [] = run only once

    async function getData() {
        var result = await fetch(url);      // 4. fetch from the url
        var data = await result.json();     // 5. convert response to JSON
        setData(data);                      // 6. update state → component re-renders
        console.log(data);
    }

    return data;                            // 7. return data to whoever called this hook
}
```

1. `useState([])` — starts with an empty array so the `.map()` in App doesn't crash before data loads
2. `useEffect` with `[]` — runs `getData()` once when the component first mounts
3. `fetch(url)` — makes the network request
4. `.json()` — parses the response body
5. `setData(data)` — updates state, triggers a re-render, App now shows the products

---

## Improved Version — with Loading and Error

The version above works but crashes silently if the fetch fails. A better custom hook handles loading and error states too.

```jsx
// hooks/useFetch.js
import { useState, useEffect } from 'react';

function useFetch(url) {
  const [data, setData]       = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError]     = useState(null);

  useEffect(() => {
    async function getData() {
      try {
        const result = await fetch(url);
        const json   = await result.json();
        setData(json);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    getData();
  }, [url]); // re-fetches if the url changes

  return { data, loading, error };
}

export default useFetch;
```

```jsx
// App.js — using the improved hook
import useFetch from './hooks/useFetch';

function App() {
  const { data, loading, error } = useFetch('https://fakestoreapi.com/products');

  if (loading) return <p>Loading...</p>;
  if (error)   return <p>Error: {error}</p>;

  return (
    <div>
      <h1>Fetch Data</h1>
      {data.map((item) => (
        <div key={item.id}>
          <h2>{item.title}</h2>
          <p>{item.description}</p>
          <p>{item.price}</p>
          <img src={item.image} alt={item.title} />
        </div>
      ))}
    </div>
  );
}

export default App;
```

---

## Reusing the Same Hook in Multiple Components

This is the real power. The same hook can be called in any component with a different URL.

```jsx
function ProductList() {
  const { data, loading } = useFetch('https://fakestoreapi.com/products');
  // ...
}

function SingleProduct({ id }) {
  const { data, loading } = useFetch(`https://fakestoreapi.com/products/${id}`);
  // ...
}

function Categories() {
  const { data, loading } = useFetch('https://fakestoreapi.com/products/categories');
  // ...
}
```

Each call to `useFetch` is completely **independent** — they each have their own state, their own loading flag, their own data. Only the logic is shared.

---

## Quick Reference

| | Without Custom Hook | With Custom Hook |
|---|---|---|
| Fetch logic lives in | The component | Separate `useFetch.js` |
| Reusable? | ❌ Copy-paste needed | ✅ Call from any component |
| Component size | Large — does everything | Small — only renders |
| Loading/error handling | Must add to every component | Once in the hook |

---

## File Structure

```
src/
  hooks/
    useFetch.js       ← custom hook
  App.js              ← uses the hook
```

---