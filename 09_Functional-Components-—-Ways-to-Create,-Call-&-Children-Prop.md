<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h2>1. Ways to Create a Functional Component</h2>
<h3>A. Function Declaration</h3>
<p>The classic way. Uses the <code>function</code> keyword.</p>
<pre><code class="language-jsx">function Greeting() {
  return &lt;h1&gt;Hello, World!&lt;/h1&gt;;
}
</code></pre>
<h3>B. Arrow Function (assigned to a variable)</h3>
<p>The modern, concise way. Most commonly used in React projects today.</p>
<pre><code class="language-jsx">const Greeting = () =&gt; {
  return &lt;h1&gt;Hello, World!&lt;/h1&gt;;
};
</code></pre>
<h3>C. Arrow Function with Implicit Return</h3>
<p>If the JSX fits in one expression, you can skip the <code>return</code> keyword and <code>{ }</code> by wrapping JSX in <code>( )</code>.</p>
<pre><code class="language-jsx">const Greeting = () =&gt; (
  &lt;h1&gt;Hello, World!&lt;/h1&gt;
);
</code></pre>
<blockquote>
<p>Only works when you are returning JSX directly with no logic before it.</p>
</blockquote>
<h3>D. Arrow Function — Single Line (no parentheses)</h3>
<p>For very simple components with a single element and no wrapping needed.</p>
<pre><code class="language-jsx">const Greeting = () =&gt; &lt;h1&gt;Hello, World!&lt;/h1&gt;;
</code></pre>
<hr>
<h2>2. Ways to Call (Use) a Component</h2>
<h3>A. Self-closing Tag</h3>
<p>Use when the component has no children content passed into it.</p>
<pre><code class="language-jsx">&lt;Greeting /&gt;
</code></pre>
<h3>B. Opening and Closing Tag</h3>
<p>Use when you want to pass children content inside the component.</p>
<pre><code class="language-jsx">&lt;Greeting&gt;Some content here&lt;/Greeting&gt;
</code></pre>
<h3>C. With Props</h3>
<p>Pass data into the component using attributes.</p>
<pre><code class="language-jsx">&lt;Greeting name="Arjun" age={22} /&gt;
</code></pre>
<h3>D. Storing in a Variable</h3>
<p>You can store a component call in a variable and use it in JSX.</p>
<pre><code class="language-jsx">const greetingElement = &lt;Greeting name="Arjun" /&gt;;

function App() {
  return (
    &lt;div&gt;
      {greetingElement}
    &lt;/div&gt;
  );
}
</code></pre>
<h3>E. Calling as a Function (not recommended)</h3>
<p>Technically works but bypasses React's rendering system — avoid this.</p>
<pre><code class="language-jsx">// ❌ Avoid
{Greeting()}

// ✅ Always use JSX tag syntax
&lt;Greeting /&gt;
</code></pre>
<hr>
<h2>3. The <code>children</code> Prop</h2>
<p>Every component automatically receives a special prop called <strong><code>children</code></strong>. It holds whatever JSX or content is placed <strong>between the opening and closing tags</strong> of a component.</p>
<h3>Basic Example</h3>
<pre><code class="language-jsx">function Card(props) {
  return (
    &lt;div style={{ border: '1px solid #ccc', padding: '20px', borderRadius: '8px' }}&gt;
      {props.children}
    &lt;/div&gt;
  );
}

// Usage — anything between &lt;Card&gt; and &lt;/Card&gt; becomes props.children
function App() {
  return (
    &lt;Card&gt;
      &lt;h2&gt;My Title&lt;/h2&gt;
      &lt;p&gt;Some description text here.&lt;/p&gt;
    &lt;/Card&gt;
  );
}
</code></pre>
<p><strong>Renders:</strong></p>
<pre><code>┌─────────────────────────────┐
│ My Title                    │
│ Some description text here. │
└─────────────────────────────┘
</code></pre>
<p>The <code>Card</code> component does not need to know what is inside it — it just wraps and displays whatever is passed as <code>children</code>.</p>
<hr>
<h3>With Destructuring</h3>
<p>Instead of writing <code>props.children</code>, you can destructure directly in the parameter.</p>
<pre><code class="language-jsx">function Card({ children }) {
  return (
    &lt;div style={{ border: '1px solid #ccc', padding: '20px' }}&gt;
      {children}
    &lt;/div&gt;
  );
}
</code></pre>
<hr>
<h3>Children Can Be Anything</h3>
<p>Children are not limited to JSX elements — they can be text, numbers, other components, or a mix.</p>
<pre><code class="language-jsx">// Plain text
&lt;Card&gt;Just some plain text&lt;/Card&gt;

// Number
&lt;Card&gt;{42}&lt;/Card&gt;

// Another component
&lt;Card&gt;
  &lt;Greeting name="Arjun" /&gt;
&lt;/Card&gt;

// Mix of everything
&lt;Card&gt;
  &lt;h2&gt;Title&lt;/h2&gt;
  &lt;p&gt;Paragraph&lt;/p&gt;
  &lt;button&gt;Click Me&lt;/button&gt;
&lt;/Card&gt;
</code></pre>
<hr>
<h3><code>children</code> with Other Props Together</h3>
<p><code>children</code> is just a prop — it works alongside any other props you define.</p>
<pre><code class="language-jsx">function Alert({ type, children }) {
  const colors = {
    success: '#d4edda',
    error:   '#f8d7da',
    warning: '#fff3cd',
  };

  return (
    &lt;div style={{ backgroundColor: colors[type], padding: '12px', borderRadius: '4px' }}&gt;
      {children}
    &lt;/div&gt;
  );
}

// Usage
function App() {
  return (
    &lt;div&gt;
      &lt;Alert type="success"&gt;
        &lt;strong&gt;Done!&lt;/strong&gt; Your file was saved.
      &lt;/Alert&gt;

      &lt;Alert type="error"&gt;
        &lt;strong&gt;Oops!&lt;/strong&gt; Something went wrong.
      &lt;/Alert&gt;

      &lt;Alert type="warning"&gt;
        Please review before submitting.
      &lt;/Alert&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<hr>
<h2>4. Component Creation — Side by Side</h2>
<pre><code class="language-jsx">// A — Function Declaration
function Box() {
  return &lt;div className="box"&gt;Hello&lt;/div&gt;;
}

// B — Arrow Function with return
const Box = () =&gt; {
  return &lt;div className="box"&gt;Hello&lt;/div&gt;;
};

// C — Arrow Function with implicit return
const Box = () =&gt; (
  &lt;div className="box"&gt;Hello&lt;/div&gt;
);

// D — Arrow Function single line
const Box = () =&gt; &lt;div className="box"&gt;Hello&lt;/div&gt;;

// All four render exactly the same output
</code></pre>
<hr>
<h2>Quick Reference</h2>

Topic | Syntax
-- | --
Function declaration | function Name() { return <JSX /> }
Arrow function | const Name = () => { return <JSX /> }
Implicit return | const Name = () => (<JSX />)
Single line | const Name = () => <JSX />
Self-closing call | <Name />
With children | <Name>content</Name>
With props | <Name title="Hi" count={5} />
Access children | props.children or { children }


<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/react-components.md">React Components</a> · <a href="https://claude.ai/chat/jsx-attributes-expressions.md">JSX Attributes &amp; Expressions</a> · <a href="https://claude.ai/chat/component-styling.md">Component Styling</a></em></p></body></html><!--EndFragment-->
</body>
</html># Functional Components — Ways to Create, Call & Children Prop

---

## 1. Ways to Create a Functional Component

### A. Function Declaration

The classic way. Uses the `function` keyword.

```jsx
function Greeting() {
  return <h1>Hello, World!</h1>;
}
```

### B. Arrow Function (assigned to a variable)

The modern, concise way. Most commonly used in React projects today.

```jsx
const Greeting = () => {
  return <h1>Hello, World!</h1>;
};
```

### C. Arrow Function with Implicit Return

If the JSX fits in one expression, you can skip the `return` keyword and `{ }` by wrapping JSX in `( )`.

```jsx
const Greeting = () => (
  <h1>Hello, World!</h1>
);
```

> Only works when you are returning JSX directly with no logic before it.

### D. Arrow Function — Single Line (no parentheses)

For very simple components with a single element and no wrapping needed.

```jsx
const Greeting = () => <h1>Hello, World!</h1>;
```

---

## 2. Ways to Call (Use) a Component

### A. Self-closing Tag

Use when the component has no children content passed into it.

```jsx
<Greeting />
```

### B. Opening and Closing Tag

Use when you want to pass children content inside the component.

```jsx
<Greeting>Some content here</Greeting>
```

### C. With Props

Pass data into the component using attributes.

```jsx
<Greeting name="Arjun" age={22} />
```

### D. Storing in a Variable

You can store a component call in a variable and use it in JSX.

```jsx
const greetingElement = <Greeting name="Arjun" />;

function App() {
  return (
    <div>
      {greetingElement}
    </div>
  );
}
```

### E. Calling as a Function (not recommended)

Technically works but bypasses React's rendering system — avoid this.

```jsx
// ❌ Avoid
{Greeting()}

// ✅ Always use JSX tag syntax
<Greeting />
```

---

## 3. The `children` Prop

Every component automatically receives a special prop called **`children`**. It holds whatever JSX or content is placed **between the opening and closing tags** of a component.

### Basic Example

```jsx
function Card(props) {
  return (
    <div style={{ border: '1px solid #ccc', padding: '20px', borderRadius: '8px' }}>
      {props.children}
    </div>
  );
}

// Usage — anything between <Card> and </Card> becomes props.children
function App() {
  return (
    <Card>
      <h2>My Title</h2>
      <p>Some description text here.</p>
    </Card>
  );
}
```

**Renders:**
```
┌─────────────────────────────┐
│ My Title                    │
│ Some description text here. │
└─────────────────────────────┘
```

The `Card` component does not need to know what is inside it — it just wraps and displays whatever is passed as `children`.

---

### With Destructuring

Instead of writing `props.children`, you can destructure directly in the parameter.

```jsx
function Card({ children }) {
  return (
    <div style={{ border: '1px solid #ccc', padding: '20px' }}>
      {children}
    </div>
  );
}
```

---

### Children Can Be Anything

Children are not limited to JSX elements — they can be text, numbers, other components, or a mix.

```jsx
// Plain text
<Card>Just some plain text</Card>

// Number
<Card>{42}</Card>

// Another component
<Card>
  <Greeting name="Arjun" />
</Card>

// Mix of everything
<Card>
  <h2>Title</h2>
  <p>Paragraph</p>
  <button>Click Me</button>
</Card>
```

---

### `children` with Other Props Together

`children` is just a prop — it works alongside any other props you define.

```jsx
function Alert({ type, children }) {
  const colors = {
    success: '#d4edda',
    error:   '#f8d7da',
    warning: '#fff3cd',
  };

  return (
    <div style={{ backgroundColor: colors[type], padding: '12px', borderRadius: '4px' }}>
      {children}
    </div>
  );
}

// Usage
function App() {
  return (
    <div>
      <Alert type="success">
        <strong>Done!</strong> Your file was saved.
      </Alert>

      <Alert type="error">
        <strong>Oops!</strong> Something went wrong.
      </Alert>

      <Alert type="warning">
        Please review before submitting.
      </Alert>
    </div>
  );
}
```

---

## 4. Component Creation — Side by Side

```jsx
// A — Function Declaration
function Box() {
  return <div className="box">Hello</div>;
}

// B — Arrow Function with return
const Box = () => {
  return <div className="box">Hello</div>;
};

// C — Arrow Function with implicit return
const Box = () => (
  <div className="box">Hello</div>
);

// D — Arrow Function single line
const Box = () => <div className="box">Hello</div>;

// All four render exactly the same output
```

---

## Quick Reference

| Topic | Syntax |
|---|---|
| Function declaration | `function Name() { return <JSX /> }` |
| Arrow function | `const Name = () => { return <JSX /> }` |
| Implicit return | `const Name = () => (<JSX />)` |
| Single line | `const Name = () => <JSX />` |
| Self-closing call | `<Name />` |
| With children | `<Name>content</Name>` |
| With props | `<Name title="Hi" count={5} />` |
| Access children | `props.children` or `{ children }` |

---

