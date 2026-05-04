## What is useMemo?
 
Every time state changes, React **re-renders the component** — meaning all the code inside the function runs again from top to bottom. This includes every calculation, every function call, everything.
 
`useMemo` is a hook that **remembers the result of a calculation** and only recalculates it when its dependencies change. If the dependencies didn't change, it returns the cached result and skips the calculation.
 
```jsx
const result = useMemo(() => {
  return heavyCalculation();
}, [dependency]);
```
 
---
 
## The Problem — Without useMemo
 
Look at this example. Every time the counter button is clicked, the component re-renders. Both `sum` and `sumnotmemo` recalculate on every render — even though `num1` and `num2` never change.
 
```jsx
import { useMemo, useState } from 'react';
 
function App() {
  const [counter, setCounter] = useState(0);
 
  let num1 = 30;
  let num2 = 2;
 
  // ❌ runs on EVERY render — even when num1 and num2 didn't change
  let sumnotmemo = (() => {
    console.log("Calculating Sum without memo");
    return num1 + num2;
  })();
 
  return (
    <div>
      <h1>Counter</h1>
      <button onClick={() => setCounter(counter + 1)}>Counter</button>
      <p>{counter}</p>
      <p>sum without memo: {sumnotmemo}</p>
    </div>
  );
}
```
 
Every button click → re-render → `sumnotmemo` recalculates → logs "Calculating Sum without memo" every single time. For a simple addition this is fine, but for a heavy calculation this is wasteful.
 
---
 
## With useMemo
 
```jsx
import { useMemo, useState } from 'react';
 
function App() {
  const [counter, setCounter] = useState(0);
 
  let num1 = 30;
  let num2 = 2;
 
  // ✅ only recalculates when num1 or num2 changes
  let sum = useMemo(() => {
    console.log("Calculating Sum");
    return num1 + num2;
  }, [num1, num2]);
 
  // ❌ recalculates on every render
  let sumnotmemo = (() => {
    console.log("Calculating Sum without memo");
    return num1 + num2;
  })();
 
  return (
    <div>
      <h1>Counter</h1>
      <button onClick={() => setCounter(counter + 1)}>Counter</button>
      <p>{counter}</p>
      <p>sum : {sum}</p>
      <p>sum without memo : {sumnotmemo}</p>
    </div>
  );
}
 
export default App;
```
 
### What you will see in the console
 
| Action | "Calculating Sum" | "Calculating Sum without memo" |
|---|---|---|
| First render | ✅ runs once | ✅ runs once |
| Click counter button | ❌ skipped | ✅ runs again |
| Click counter button again | ❌ skipped | ✅ runs again |
 
`useMemo` sees that `num1` and `num2` haven't changed so it returns the cached `32` and skips the function entirely. The non-memo version runs every single time.
 
---
 
## How the Dependency Array Works
 
Just like `useEffect`, `useMemo` takes a dependency array as the second argument.
 
```jsx
// Only recalculates when num1 or num2 changes
const sum = useMemo(() => num1 + num2, [num1, num2]);
 
// Calculates once on first render, never again
const sum = useMemo(() => num1 + num2, []);
 
// Recalculates on every render — pointless, same as no memo
const sum = useMemo(() => num1 + num2);
```
 
---
 
## Real World Use Cases
 
---
 
### 1. Filtering a Large List
 
Without memo, the filter runs on every render — even if the list and search term didn't change.
 
```jsx
import { useMemo, useState } from 'react';
 
function ProductList({ products }) {
  const [search, setSearch] = useState('');
  const [darkMode, setDarkMode] = useState(false); // unrelated state
 
  // ✅ only re-filters when products or search changes
  // clicking darkMode toggle won't re-run this filter
  const filtered = useMemo(() => {
    console.log('Filtering products...');
    return products.filter(p =>
      p.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [products, search]);
 
  return (
    <div>
      <input value={search} onChange={e => setSearch(e.target.value)} placeholder="Search" />
      <button onClick={() => setDarkMode(!darkMode)}>Toggle Theme</button>
      {filtered.map(p => <p key={p.id}>{p.name}</p>)}
    </div>
  );
}
```
 
---
 
### 2. Sorting a List
 
Sorting is O(n log n) — expensive on large data. Wrap it in `useMemo` so it only sorts when the data or sort order changes.
 
```jsx
const sortedProducts = useMemo(() => {
  return [...products].sort((a, b) => a.price - b.price);
}, [products]);
```
 
---
 
### 3. Expensive Maths / Data Processing
 
```jsx
const stats = useMemo(() => {
  const total   = orders.reduce((sum, o) => sum + o.amount, 0);
  const average = total / orders.length;
  const highest = Math.max(...orders.map(o => o.amount));
  return { total, average, highest };
}, [orders]); // only recalculates when orders change
```
 
---
 
## Drawbacks of useMemo
 
### 1. Extra memory usage
`useMemo` stores the cached result in memory. For simple calculations, the memory used to cache is more than the cost of just recalculating.
 
### 2. Makes code harder to read
Wrapping everything in `useMemo` adds boilerplate and makes the code more complex to follow — especially for new developers.
 
### 3. Wrong dependencies cause bugs
If you forget to add a dependency, `useMemo` returns a stale cached value.
 
```jsx
// ❌ Bug — num2 changed but useMemo doesn't know because it's not listed
const sum = useMemo(() => num1 + num2, [num1]); // num2 missing from deps
```
 
### 4. Premature optimisation
This is the most common mistake. Developers add `useMemo` everywhere "just in case" — but for cheap calculations like adding two numbers, the overhead of `useMemo` itself (comparing dependencies, storing cache) is actually **slower** than just recalculating.
 
---
 
## When to Use and When NOT to Use
 
| Use useMemo ✅ | Don't use useMemo ❌ |
|---|---|
| Filtering or sorting large arrays (1000+ items) | Simple calculations like `num1 + num2` |
| Heavy data processing (stats, transformations) | Calculations that run in microseconds |
| Result is used by many child components | Component renders rarely anyway |
| Re-render is visibly slow without it | You haven't measured a performance issue |
 
> **Rule of thumb** — only add `useMemo` when you can actually see or measure a performance problem. Don't add it as a habit.
 
---
 
## useMemo vs useEffect
 
They look similar but are very different:
 
| | useMemo | useEffect |
|---|---|---|
| Purpose | Cache a **calculated value** | Run a **side effect** |
| Returns | The calculated value | Nothing |
| Runs | During render | After render |
| Use for | Expensive calculations | Fetch, timers, DOM updates |
 
---
 
## Quick Reference
 
| Goal | Code |
|---|---|
| Cache a calculation | `const val = useMemo(() => heavyFn(), [dep])` |
| Run once only | `useMemo(() => fn(), [])` |
| Run when dep changes | `useMemo(() => fn(), [dep])` |
| Filter a list | `useMemo(() => list.filter(...), [list, query])` |
| Sort a list | `useMemo(() => [...list].sort(...), [list])` |
 
---