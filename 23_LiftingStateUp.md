## The Problem
 
Two sibling components need to share the same data. But siblings can't directly talk to each other in React — data only flows **down** via props.
 
```
App
 ├── InputBox    (user types here)
 └── DisplayBox  (needs to show what user typed)
```
 
`InputBox` has the value in its own state — but `DisplayBox` has no way to access it.
 
```jsx
// ❌ State is trapped inside InputBox — DisplayBox can't see it
function InputBox() {
  const [text, setText] = useState('');
  return <input value={text} onChange={e => setText(e.target.value)} />;
}
 
function DisplayBox() {
  return <p>???</p>; // no way to get the value from InputBox
}
 
function App() {
  return (
    <>
      <InputBox />
      <DisplayBox />
    </>
  );
}
```
 
---
 
## The Solution — Lift State Up to the Parent
 
Move the state from `InputBox` up to `App`. Now `App` owns the data and can pass it to both children.
 
```
App  ← state lives here
 ├── InputBox    ← receives setter function as prop
 └── DisplayBox  ← receives value as prop
```
 
```jsx
import { useState } from 'react';
 
// Child 1 — receives value and onChange from parent
function InputBox({ text, onTextChange }) {
  return (
    <input
      value={text}
      onChange={e => onTextChange(e.target.value)}
      placeholder="Type something"
    />
  );
}
 
// Child 2 — receives value from parent
function DisplayBox({ text }) {
  return <p>You typed: {text}</p>;
}
 
// Parent — owns the state, passes it down
function App() {
  const [text, setText] = useState('');
 
  return (
    <>
      <InputBox text={text} onTextChange={setText} />
      <DisplayBox text={text} />
    </>
  );
}
```
 
Now both components are in sync — `InputBox` updates the state, `DisplayBox` displays it, and `App` is the single source of truth.
 
---
 
## How Data Flows
 
```
User types in InputBox
        │
        ▼
onTextChange(value) called   ← prop from App
        │
        ▼
setText(value) runs in App   ← state updates
        │
        ▼
App re-renders
        │
   ┌────┴────┐
   ▼         ▼
InputBox   DisplayBox
(value)    (value)     ← both get the new value
```
 
---
 
## Another Example — Temperature in Two Units
 
Two inputs — Celsius and Fahrenheit — must stay in sync with each other.
 
```jsx
import { useState } from 'react';
 
function CelsiusInput({ value, onChange }) {
  return (
    <div>
      <label>Celsius: </label>
      <input
        type="number"
        value={value}
        onChange={e => onChange(e.target.value)}
      />
    </div>
  );
}
 
function FahrenheitInput({ value, onChange }) {
  return (
    <div>
      <label>Fahrenheit: </label>
      <input
        type="number"
        value={value}
        onChange={e => onChange(e.target.value)}
      />
    </div>
  );
}
 
// Parent owns the state and handles conversion
function App() {
  const [celsius, setCelsius] = useState('');
 
  function handleCelsiusChange(val) {
    setCelsius(val);
  }
 
  function handleFahrenheitChange(val) {
    setCelsius(((val - 32) * 5) / 9); // convert back to celsius
  }
 
  const fahrenheit = celsius !== '' ? (celsius * 9) / 5 + 32 : '';
 
  return (
    <div>
      <h2>Temperature Converter</h2>
      <CelsiusInput    value={celsius}    onChange={handleCelsiusChange} />
      <FahrenheitInput value={fahrenheit} onChange={handleFahrenheitChange} />
    </div>
  );
}
```
 
Only **one state** (`celsius`) lives in the parent. Both inputs derive from it — changing either one updates the shared state and both stay in sync.
 
---
 
## Lifting State Up vs useContext
 
Both solve sharing data between components — but for different situations.
 
| | Lifting State Up | useContext |
|---|---|---|
| Best for | 2–3 nearby components | Many deeply nested components |
| How | Move state to common parent | Store data in a central context |
| Data flow | Props | Context API |
| Complexity | Simple | More setup |
 
> If you only have two siblings that need shared data — lift state up. If the data needs to reach components deep in the tree — use Context.
 
---
 