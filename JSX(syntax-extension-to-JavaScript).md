<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JSX — JavaScript Syntax Extension Wiki</h1>
<p>JSX stands for <strong>JavaScript XML</strong>. It is a syntax extension to JavaScript that lets you write HTML-like markup directly inside JavaScript code. JSX is not valid JavaScript on its own — it gets compiled by <strong>Babel</strong> into regular JavaScript before the browser runs it.</p>
<hr>
<h2>🔀 The Evolution: 4 Ways to Render a Heading</h2>
<p>To understand <em>why</em> JSX exists, let's render a simple <code>&lt;h1&gt;Hello, World!&lt;/h1&gt;</code> four different ways.</p>
<hr>
<h3>1️⃣ Plain HTML — <code>index.html</code></h3>
<p>The traditional way. HTML lives in its own file.</p>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
  &lt;head&gt;
    &lt;title&gt;My App&lt;/title&gt;
  &lt;/head&gt;
  &lt;body&gt;
    &lt;h1&gt;Hello, World!&lt;/h1&gt;
  &lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p>✅ Simple and readable.<br>
❌ Static — you cannot dynamically change content without JavaScript.</p>
<hr>
<h3>2️⃣ Vanilla JavaScript — <code>app.js</code> (using the DOM)</h3>
<p>JavaScript manipulates the HTML page by selecting elements and setting their content.</p>
<pre><code class="language-html">&lt;!-- index.html --&gt;
&lt;body&gt;
  &lt;div id="root"&gt;&lt;/div&gt;
  &lt;script src="app.js"&gt;&lt;/script&gt;
&lt;/body&gt;
</code></pre>
<pre><code class="language-js">// app.js
const heading = document.createElement('h1');
heading.textContent = 'Hello, World!';

const root = document.getElementById('root');
root.appendChild(heading);
</code></pre>
<p>✅ Dynamic — content can change at runtime.<br>
❌ Verbose and hard to manage as your UI grows. You are manually building the DOM piece by piece.</p>
<hr>
<h3>3️⃣ React Without JSX — <code>app.js</code> (using <code>React.createElement</code>)</h3>
<p>React provides a JavaScript function to create UI elements. No HTML file syntax needed.</p>
<pre><code class="language-js">// app.js
import React from 'react';
import ReactDOM from 'react-dom/client';

const heading = React.createElement('h1', null, 'Hello, World!');

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(heading);
</code></pre>
<p><code>React.createElement(type, props, ...children)</code> takes:</p>
<ul>
<li><strong>type</strong> — the HTML tag as a string (<code>'h1'</code>, <code>'div'</code>, etc.)</li>
<li><strong>props</strong> — attributes like <code>{ className: 'title', id: 'main' }</code>, or <code>null</code> if none</li>
<li><strong>children</strong> — the content inside the element</li>
</ul>
<p>✅ Pure JavaScript — no special syntax required.<br>
❌ Very hard to read and write for complex UIs. Deeply nested components become unmanageable quickly.</p>
<hr>
<h3>4️⃣ React With JSX — <code>app.jsx</code> ✅ Recommended</h3>
<p>JSX lets you write HTML-like syntax directly in JavaScript. Babel compiles it into <code>React.createElement()</code> calls behind the scenes.</p>
<pre><code class="language-jsx">// app.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';

function App() {
  return &lt;h1&gt;Hello, World!&lt;/h1&gt;;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(&lt;App /&gt;);
</code></pre>
<p>Under the hood, Babel transforms <code>&lt;h1&gt;Hello, World!&lt;/h1&gt;</code> into:</p>
<pre><code class="language-js">React.createElement('h1', null, 'Hello, World!')
</code></pre>
<p>✅ Readable — looks like HTML, familiar to anyone who knows web development.<br>
✅ Powerful — you can embed JavaScript expressions directly inside your markup.<br>
✅ Industry standard for React development.</p>
<hr>
<h2>🔗 Embedding JavaScript in JSX</h2>
<p>Use <code>{ }</code> curly braces to inject any JavaScript expression inside JSX.</p>
<pre><code class="language-jsx">const name = 'Arjun';
const age = 22;

function App() {
  return (
    &lt;div&gt;
      &lt;h1&gt;Hello, {name}!&lt;/h1&gt;
      &lt;p&gt;You are {age &gt; 18 ? 'an adult' : 'a minor'}.&lt;/p&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<hr>
<h2>⚠️ JSX Limitations &amp; Rules</h2>
<p>JSX looks like HTML but it is not HTML. Because JSX is compiled into JavaScript, certain HTML attributes conflict with reserved JavaScript keywords. Here are the key differences:</p>
<hr>
<h3>1. <code>class</code> → <code>className</code></h3>
<p><strong>Reason:</strong> <code>class</code> is a <strong>reserved keyword</strong> in JavaScript (used to define ES6 classes). Using <code>class</code> as an attribute name inside JSX would confuse the JavaScript parser.</p>
<pre><code class="language-jsx">// ❌ Wrong — 'class' is a JS keyword
&lt;h1 class="title"&gt;Hello&lt;/h1&gt;

// ✅ Correct
&lt;h1 className="title"&gt;Hello&lt;/h1&gt;
</code></pre>
<hr>
<h3>2. <code>for</code> → <code>htmlFor</code></h3>
<p><strong>Reason:</strong> <code>for</code> is also a <strong>reserved keyword</strong> in JavaScript (used in <code>for</code> loops). It is renamed in JSX to avoid the conflict.</p>
<pre><code class="language-jsx">// ❌ Wrong
&lt;label for="email"&gt;Email&lt;/label&gt;

// ✅ Correct
&lt;label htmlFor="email"&gt;Email&lt;/label&gt;
</code></pre>
<hr>
<h3>3. Must Return a Single Root Element</h3>
<p>JSX expressions must have <strong>one parent element</strong>. You cannot return two sibling elements side by side.</p>
<pre><code class="language-jsx">// ❌ Wrong — two root elements
return (
  &lt;h1&gt;Hello&lt;/h1&gt;
  &lt;p&gt;Welcome&lt;/p&gt;
);

// ✅ Option 1 — wrap in a div
return (
  &lt;div&gt;
    &lt;h1&gt;Hello&lt;/h1&gt;
    &lt;p&gt;Welcome&lt;/p&gt;
  &lt;/div&gt;
);

// ✅ Option 2 — use a Fragment (renders no extra DOM element)
return (
  &lt;&gt;
    &lt;h1&gt;Hello&lt;/h1&gt;
    &lt;p&gt;Welcome&lt;/p&gt;
  &lt;/&gt;
);
</code></pre>
<hr>
<h3>4. All Tags Must Be Closed</h3>
<p>HTML allows some tags to be left unclosed (e.g., <code>&lt;br&gt;</code>, <code>&lt;img&gt;</code>). JSX requires <strong>every tag to be self-closed or explicitly closed</strong>.</p>
<pre><code class="language-jsx">// ❌ Wrong
&lt;br&gt;
&lt;img src="photo.png"&gt;
&lt;input type="text"&gt;

// ✅ Correct
&lt;br /&gt;
&lt;img src="photo.png" /&gt;
&lt;input type="text" /&gt;
</code></pre>
<hr>
<h3>5. camelCase for Event Attributes</h3>
<p>HTML event attributes are all lowercase. In JSX they are written in <strong>camelCase</strong> because JSX maps them to JavaScript DOM event properties.</p>
<pre><code class="language-jsx">// ❌ Wrong — HTML style
&lt;button onclick="handleClick()"&gt;Click Me&lt;/button&gt;

// ✅ Correct — JSX style
&lt;button onClick={handleClick}&gt;Click Me&lt;/button&gt;
</code></pre>
<p>Common examples:</p>

HTML Attribute | JSX Equivalent
-- | --
onclick | onClick
onchange | onChange
onsubmit | onSubmit
onmouseover | onMouseOver


<hr>
<h2>🔄 What Babel Does Behind the Scenes</h2>
<p>When you write JSX, Babel transforms it before the browser sees it:</p>
<p><strong>You write:</strong></p>
<pre><code class="language-jsx">function App() {
  return (
    &lt;div className="container"&gt;
      &lt;h1&gt;Hello, {name}&lt;/h1&gt;
      &lt;button onClick={handleClick}&gt;Click&lt;/button&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<p><strong>Babel compiles it to:</strong></p>
<pre><code class="language-js">function App() {
  return React.createElement(
    'div',
    { className: 'container' },
    React.createElement('h1', null, 'Hello, ', name),
    React.createElement('button', { onClick: handleClick }, 'Click')
  );
}
</code></pre>
<p>This is exactly why JSX rules exist — the output must be valid JavaScript.</p>
<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/react-project-structure.md">React Project Structure</a></em></p></body></html><!--EndFragment-->
</body>
</html># JSX — JavaScript Syntax Extension Wiki

JSX stands for **JavaScript XML**. It is a syntax extension to JavaScript that lets you write HTML-like markup directly inside JavaScript code. JSX is not valid JavaScript on its own — it gets compiled by **Babel** into regular JavaScript before the browser runs it.

---

## 🔀 The Evolution: 4 Ways to Render a Heading

To understand *why* JSX exists, let's render a simple `<h1>Hello, World!</h1>` four different ways.

---

### 1️⃣ Plain HTML — `index.html`

The traditional way. HTML lives in its own file.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My App</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
  </body>
</html>
```

✅ Simple and readable.  
❌ Static — you cannot dynamically change content without JavaScript.

---

### 2️⃣ Vanilla JavaScript — `app.js` (using the DOM)

JavaScript manipulates the HTML page by selecting elements and setting their content.

```html
<!-- index.html -->
<body>
  <div id="root"></div>
  <script src="app.js"></script>
</body>
```

```js
// app.js
const heading = document.createElement('h1');
heading.textContent = 'Hello, World!';

const root = document.getElementById('root');
root.appendChild(heading);
```

✅ Dynamic — content can change at runtime.  
❌ Verbose and hard to manage as your UI grows. You are manually building the DOM piece by piece.

---

### 3️⃣ React Without JSX — `app.js` (using `React.createElement`)

React provides a JavaScript function to create UI elements. No HTML file syntax needed.

```js
// app.js
import React from 'react';
import ReactDOM from 'react-dom/client';

const heading = React.createElement('h1', null, 'Hello, World!');

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(heading);
```

`React.createElement(type, props, ...children)` takes:
- **type** — the HTML tag as a string (`'h1'`, `'div'`, etc.)
- **props** — attributes like `{ className: 'title', id: 'main' }`, or `null` if none
- **children** — the content inside the element

✅ Pure JavaScript — no special syntax required.  
❌ Very hard to read and write for complex UIs. Deeply nested components become unmanageable quickly.

---

### 4️⃣ React With JSX — `app.jsx` ✅ Recommended

JSX lets you write HTML-like syntax directly in JavaScript. Babel compiles it into `React.createElement()` calls behind the scenes.

```jsx
// app.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';

function App() {
  return <h1>Hello, World!</h1>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

Under the hood, Babel transforms `<h1>Hello, World!</h1>` into:

```js
React.createElement('h1', null, 'Hello, World!')
```

✅ Readable — looks like HTML, familiar to anyone who knows web development.  
✅ Powerful — you can embed JavaScript expressions directly inside your markup.  
✅ Industry standard for React development.

---

## 🔗 Embedding JavaScript in JSX

Use `{ }` curly braces to inject any JavaScript expression inside JSX.

```jsx
const name = 'Arjun';
const age = 22;

function App() {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>You are {age > 18 ? 'an adult' : 'a minor'}.</p>
    </div>
  );
}
```

---

## ⚠️ JSX Limitations & Rules

JSX looks like HTML but it is not HTML. Because JSX is compiled into JavaScript, certain HTML attributes conflict with reserved JavaScript keywords. Here are the key differences:

---

### 1. `class` → `className`

**Reason:** `class` is a **reserved keyword** in JavaScript (used to define ES6 classes). Using `class` as an attribute name inside JSX would confuse the JavaScript parser.

```jsx
// ❌ Wrong — 'class' is a JS keyword
<h1 class="title">Hello</h1>

// ✅ Correct
<h1 className="title">Hello</h1>
```

---

### 2. `for` → `htmlFor`

**Reason:** `for` is also a **reserved keyword** in JavaScript (used in `for` loops). It is renamed in JSX to avoid the conflict.

```jsx
// ❌ Wrong
<label for="email">Email</label>

// ✅ Correct
<label htmlFor="email">Email</label>
```

---

### 3. Must Return a Single Root Element

JSX expressions must have **one parent element**. You cannot return two sibling elements side by side.

```jsx
// ❌ Wrong — two root elements
return (
  <h1>Hello</h1>
  <p>Welcome</p>
);

// ✅ Option 1 — wrap in a div
return (
  <div>
    <h1>Hello</h1>
    <p>Welcome</p>
  </div>
);

// ✅ Option 2 — use a Fragment (renders no extra DOM element)
return (
  <>
    <h1>Hello</h1>
    <p>Welcome</p>
  </>
);
```

---

### 4. All Tags Must Be Closed

HTML allows some tags to be left unclosed (e.g., `<br>`, `<img>`). JSX requires **every tag to be self-closed or explicitly closed**.

```jsx
// ❌ Wrong
<br>
<img src="photo.png">
<input type="text">

// ✅ Correct
<br />
<img src="photo.png" />
<input type="text" />
```

---

### 5. camelCase for Event Attributes

HTML event attributes are all lowercase. In JSX they are written in **camelCase** because JSX maps them to JavaScript DOM event properties.

```jsx
// ❌ Wrong — HTML style
<button onclick="handleClick()">Click Me</button>

// ✅ Correct — JSX style
<button onClick={handleClick}>Click Me</button>
```

Common examples:

| HTML Attribute | JSX Equivalent |
|----------------|---------------|
| `onclick` | `onClick` |
| `onchange` | `onChange` |
| `onsubmit` | `onSubmit` |
| `onmouseover` | `onMouseOver` |

---

### 6. Inline Styles Use Objects, Not Strings

In HTML, inline styles are written as a CSS string. In JSX, they must be written as a **JavaScript object** with camelCased property names.

```jsx
// ❌ Wrong — HTML string style
<h1 style="color: red; font-size: 24px;">Hello</h1>

// ✅ Correct — JavaScript object
<h1 style={{ color: 'red', fontSize: '24px' }}>Hello</h1>
```

> The outer `{ }` injects JavaScript into JSX. The inner `{ }` is the object literal.

---

## 🧠 Quick Reference: HTML vs JSX

| HTML | JSX | Reason for Change |
|------|-----|-------------------|
| `class` | `className` | `class` is a reserved JS keyword |
| `for` | `htmlFor` | `for` is a reserved JS keyword |
| `onclick` | `onClick` | JSX uses camelCase DOM properties |
| `style="color:red"` | `style={{ color: 'red' }}` | Styles must be JS objects in JSX |
| `<br>` | `<br />` | All tags must be closed in JSX |
| Multiple root elements | Single root / Fragment | JSX compiles to one function call |

---

## 🔄 What Babel Does Behind the Scenes

When you write JSX, Babel transforms it before the browser sees it:

**You write:**
```jsx
function App() {
  return (
    <div className="container">
      <h1>Hello, {name}</h1>
      <button onClick={handleClick}>Click</button>
    </div>
  );
}
```

**Babel compiles it to:**
```js
function App() {
  return React.createElement(
    'div',
    { className: 'container' },
    React.createElement('h1', null, 'Hello, ', name),
    React.createElement('button', { onClick: handleClick }, 'Click')
  );
}
```

This is exactly why JSX rules exist — the output must be valid JavaScript.

---

