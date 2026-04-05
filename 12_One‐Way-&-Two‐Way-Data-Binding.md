<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>One-Way Data Binding</h2>
<p>Data flows in <strong>one direction only</strong> — from parent to child via props, or from state to the UI. The UI reflects the data but cannot change it directly.</p>
<pre><code class="language-jsx">import { useState } from 'react';

function App() {
  const [name, setName] = useState('Arjun');

  return (
    &lt;div&gt;
      &lt;h1&gt;{name}&lt;/h1&gt;  {/* UI reads from state — one way */}
    &lt;/div&gt;
  );
}
</code></pre>
<p>State → UI. That's it. The <code>&lt;h1&gt;</code> displays whatever is in <code>name</code>, but there is no way for the user to change <code>name</code> by interacting with the <code>&lt;h1&gt;</code>.</p>
<hr>
<h2>Two-Way Data Binding</h2>
<p>Data flows in <strong>both directions</strong> — state controls the input's displayed value, and the input updates state when the user types. They stay in sync with each other.</p>
<pre><code class="language-jsx">import { useState } from 'react';

function App() {
  const [name, setName] = useState('Arjun');

  return (
    &lt;div&gt;
      &lt;input
        type="text"
        value={name}                            // state → input (one direction)
        onChange={e =&gt; setName(e.target.value)} // input → state (other direction)
      /&gt;
      &lt;h1&gt;{name}&lt;/h1&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<ul>
<li><code>value={name}</code> — state controls what the input shows</li>
<li><code>onChange</code> — every keystroke updates state</li>
<li><code>&lt;h1&gt;{name}&lt;/h1&gt;</code> — updates instantly as the user types</li>
</ul>
<p>Both the input and the heading always show the same value because they both read from the same state.</p>
<hr>
<h2>Visual Difference</h2>
<pre><code>ONE-WAY
  State ──────────────────► UI
  'Arjun'                  &lt;h1&gt;Arjun&lt;/h1&gt;
  (user cannot change state by clicking the h1)


TWO-WAY
  State ──────────────────► Input (value={name})
  'Arjun'                  shows "Arjun"
    ▲                           │
    └───────────────────────────┘
          onChange updates state
          every time user types
</code></pre>
<hr>
<h2>Side by Side</h2>
<pre><code class="language-jsx">// ONE-WAY — display only
function OneWay() {
  const [name] = useState('Arjun');

  return &lt;h1&gt;{name}&lt;/h1&gt;; // user sees it but cannot change it
}


// TWO-WAY — display + edit
function TwoWay() {
  const [name, setName] = useState('Arjun');

  return (
    &lt;div&gt;
      &lt;input
        value={name}
        onChange={e =&gt; setName(e.target.value)}
      /&gt;
      &lt;h1&gt;{name}&lt;/h1&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<hr>
<h2>Key Points</h2>
<ul>
<li>React is <strong>one-way by default</strong> — data flows down from parent to child via props</li>
<li>Two-way binding is achieved by combining <code>value</code> and <code>onChange</code> together on an input</li>
<li>An input with only <code>value={name}</code> and no <code>onChange</code> is called a <strong>read-only input</strong> — the user cannot type in it</li>
<li>Two-way binding is what makes a form input <strong>controlled</strong> — React state is always in charge of the displayed value</li>
</ul>
<hr>
<h2>Quick Reference</h2>

  | One-Way | Two-Way
-- | -- | --
Data direction | State → UI | State ↔ Input
How | {name} in JSX | value={name} + onChange
User can edit? | ❌ No | ✅ Yes
Use case | Displaying data | Forms and inputs


<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/state-complete.md">State — Complete Guide</a> · <a href="https://claude.ai/chat/jsx-attributes-expressions.md">JSX Attributes &amp; Expressions</a></em></p></body></html><!--EndFragment-->
</body>
</html># One-Way & Two-Way Data Binding

---

## One-Way Data Binding

Data flows in **one direction only** — from parent to child via props, or from state to the UI. The UI reflects the data but cannot change it directly.

```jsx
import { useState } from 'react';

function App() {
  const [name, setName] = useState('Arjun');

  return (
    <div>
      <h1>{name}</h1>  {/* UI reads from state — one way */}
    </div>
  );
}
```

State → UI. That's it. The `<h1>` displays whatever is in `name`, but there is no way for the user to change `name` by interacting with the `<h1>`.

---

## Two-Way Data Binding

Data flows in **both directions** — state controls the input's displayed value, and the input updates state when the user types. They stay in sync with each other.

```jsx
import { useState } from 'react';

function App() {
  const [name, setName] = useState('Arjun');

  return (
    <div>
      <input
        type="text"
        value={name}                            // state → input (one direction)
        onChange={e => setName(e.target.value)} // input → state (other direction)
      />
      <h1>{name}</h1>
    </div>
  );
}
```

- `value={name}` — state controls what the input shows
- `onChange` — every keystroke updates state
- `<h1>{name}</h1>` — updates instantly as the user types

Both the input and the heading always show the same value because they both read from the same state.

---

## Visual Difference

```
ONE-WAY
  State ──────────────────► UI
  'Arjun'                  <h1>Arjun</h1>
  (user cannot change state by clicking the h1)


TWO-WAY
  State ──────────────────► Input (value={name})
  'Arjun'                  shows "Arjun"
    ▲                           │
    └───────────────────────────┘
          onChange updates state
          every time user types
```

---

## Side by Side

```jsx
// ONE-WAY — display only
function OneWay() {
  const [name] = useState('Arjun');

  return <h1>{name}</h1>; // user sees it but cannot change it
}


// TWO-WAY — display + edit
function TwoWay() {
  const [name, setName] = useState('Arjun');

  return (
    <div>
      <input
        value={name}
        onChange={e => setName(e.target.value)}
      />
      <h1>{name}</h1>
    </div>
  );
}
```

---

## Key Points

- React is **one-way by default** — data flows down from parent to child via props
- Two-way binding is achieved by combining `value` and `onChange` together on an input
- An input with only `value={name}` and no `onChange` is called a **read-only input** — the user cannot type in it
- Two-way binding is what makes a form input **controlled** — React state is always in charge of the displayed value

---

## Quick Reference

| | One-Way | Two-Way |
|---|---|---|
| Data direction | State → UI | State ↔ Input |
| How | `{name}` in JSX | `value={name}` + `onChange` |
| User can edit? | ❌ No | ✅ Yes |
| Use case | Displaying data | Forms and inputs |

---