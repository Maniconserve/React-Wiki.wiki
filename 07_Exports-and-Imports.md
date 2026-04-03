<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ES6 Exports &amp; Imports</h1>
<p>JavaScript modules let you split code across files and share only what is needed. There are two types of exports: <strong>named</strong> and <strong>default</strong>.</p>
<hr>
<h2>1. Named Exports</h2>
<p>You can export multiple things from a single file. Each export has a specific name that the importer must use.</p>
<pre><code class="language-js">// utils.js

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;
</code></pre>
<h3>Importing a Single Named Export</h3>
<pre><code class="language-js">import { add } from './utils';

console.log(add(2, 3)); // 5
</code></pre>
<h3>Importing Multiple Named Exports</h3>
<pre><code class="language-js">import { add, subtract, PI } from './utils';

console.log(add(2, 3));      // 5
console.log(subtract(5, 2)); // 3
console.log(PI);             // 3.14159
</code></pre>
<blockquote>
<p>The names inside <code>{ }</code> must <strong>exactly match</strong> the exported names.</p>
</blockquote>
<hr>
<h2>2. Aliases</h2>
<p>If an imported name is too long, conflicts with an existing variable, or you just want a shorter name, use <code>as</code> to create an alias.</p>
<pre><code class="language-js">import { subtract as minus, PI as circlePI } from './utils';

console.log(minus(10, 4)); // 6
console.log(circlePI);     // 3.14159
</code></pre>
<p>You can also alias on the export side:</p>
<pre><code class="language-js">// utils.js
function multiply(a, b) {
  return a * b;
}

export { multiply as times };
</code></pre>
<pre><code class="language-js">import { times } from './utils';

console.log(times(3, 4)); // 12
</code></pre>
<hr>
<h2>3. Default Export</h2>
<p>Each file can have <strong>one default export</strong>. It represents the main thing the file provides. No curly braces needed when importing.</p>
<pre><code class="language-js">// greet.js

export default function greet(name) {
  return `Hello, ${name}!`;
}
</code></pre>
<h3>Importing a Default Export</h3>
<pre><code class="language-js">import greet from './greet';

console.log(greet('Arjun')); // Hello, Arjun!
</code></pre>
<blockquote>
<p>You can give a default import <strong>any name</strong> you want — it does not have to match the original function name.</p>
</blockquote>
<pre><code class="language-js">import sayHello from './greet'; // ✅ also works

console.log(sayHello('Arjun')); // Hello, Arjun!
</code></pre>
<hr>
<h2>4. Importing Named and Default at the Same Time</h2>
<p>You can import both in a single statement — the default comes first, outside the <code>{ }</code>, and named exports go inside.</p>
<pre><code class="language-js">// mathUtils.js

export default function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;
</code></pre>
<pre><code class="language-js">import add, { subtract, PI } from './mathUtils';

console.log(add(2, 3));      // 5
console.log(subtract(5, 2)); // 3
console.log(PI);             // 3.14159
</code></pre>
<hr>
<h2>Quick Reference</h2>

Scenario | Syntax
-- | --
Named export | export function foo() {}
Named import (single) | import { foo } from './file'
Named import (multiple) | import { foo, bar, baz } from './file'
Named import with alias | import { foo as f } from './file'
Default export | export default function foo() {}
Default import | import foo from './file'
Default import (any name) | import myName from './file'
Default + named together | import foo, { bar, baz } from './file'


<hr>
<h2>Rules to Remember</h2>
<ul>
<li>A file can have <strong>only one</strong> <code>default</code> export but <strong>many</strong> named exports.</li>
<li>Named imports must use <code>{ }</code> and match the exported name exactly (unless aliased).</li>
<li>Default imports have <strong>no <code>{ }</code></strong> and can be named anything.</li>
<li>The default import always comes <strong>before</strong> <code>{ }</code> when combining both.</li>
</ul>
<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/jsx.md">JSX</a> · <a href="https://claude.ai/chat/react-components.md">React Components</a> · <a href="https://claude.ai/chat/react-project-structure.md">React Project Structure</a></em></p></body></html><!--EndFragment-->
</body>
</html># ES6 Exports & Imports

JavaScript modules let you split code across files and share only what is needed. There are two types of exports: **named** and **default**.

---

## 1. Named Exports

You can export multiple things from a single file. Each export has a specific name that the importer must use.

```js
// utils.js

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;
```

### Importing a Single Named Export

```js
import { add } from './utils';

console.log(add(2, 3)); // 5
```

### Importing Multiple Named Exports

```js
import { add, subtract, PI } from './utils';

console.log(add(2, 3));      // 5
console.log(subtract(5, 2)); // 3
console.log(PI);             // 3.14159
```

> The names inside `{ }` must **exactly match** the exported names.

---

## 2. Aliases

If an imported name is too long, conflicts with an existing variable, or you just want a shorter name, use `as` to create an alias.

```js
import { subtract as minus, PI as circlePI } from './utils';

console.log(minus(10, 4)); // 6
console.log(circlePI);     // 3.14159
```

You can also alias on the export side:

```js
// utils.js
function multiply(a, b) {
  return a * b;
}

export { multiply as times };
```

```js
import { times } from './utils';

console.log(times(3, 4)); // 12
```

---

## 3. Default Export

Each file can have **one default export**. It represents the main thing the file provides. No curly braces needed when importing.

```js
// greet.js

export default function greet(name) {
  return `Hello, ${name}!`;
}
```

### Importing a Default Export

```js
import greet from './greet';

console.log(greet('Arjun')); // Hello, Arjun!
```

> You can give a default import **any name** you want — it does not have to match the original function name.

```js
import sayHello from './greet'; // ✅ also works

console.log(sayHello('Arjun')); // Hello, Arjun!
```

---

## 4. Importing Named and Default at the Same Time

You can import both in a single statement — the default comes first, outside the `{ }`, and named exports go inside.

```js
// mathUtils.js

export default function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;
```

```js
import add, { subtract, PI } from './mathUtils';

console.log(add(2, 3));      // 5
console.log(subtract(5, 2)); // 3
console.log(PI);             // 3.14159
```

---

## Quick Reference

| Scenario | Syntax |
|---|---|
| Named export | `export function foo() {}` |
| Named import (single) | `import { foo } from './file'` |
| Named import (multiple) | `import { foo, bar, baz } from './file'` |
| Named import with alias | `import { foo as f } from './file'` |
| Default export | `export default function foo() {}` |
| Default import | `import foo from './file'` |
| Default import (any name) | `import myName from './file'` |
| Default + named together | `import foo, { bar, baz } from './file'` |

---

## Rules to Remember

- A file can have **only one** `default` export but **many** named exports.
- Named imports must use `{ }` and match the exported name exactly (unless aliased).
- Default imports have **no `{ }`** and can be named anything.
- The default import always comes **before** `{ }` when combining both.

---