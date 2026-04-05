<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1>
<h2>The Problem React Solves</h2>
<p>Updating the real browser DOM is slow. Every time you change something — a counter, a name, a list — the browser has to repaint and reflow the page. If you update everything on every change, even the parts that didn't change, it becomes very slow for large UIs.</p>
<hr>
<h2>How the Browser DOM Works (Plain HTML + JS)</h2>
<p>In plain HTML and JavaScript, when you update the UI, you manually find the element and change it. The browser has no idea what changed — it just does what you tell it.</p>
<pre><code class="language-html">&lt;!-- index.html --&gt;
&lt;div id="app"&gt;
  &lt;h1 id="title"&gt;Hello&lt;/h1&gt;
  &lt;p id="count"&gt;Count: 0&lt;/p&gt;
  &lt;button onclick="increment()"&gt;Add&lt;/button&gt;
&lt;/div&gt;
</code></pre>
<pre><code class="language-js">// app.js
let count = 0;

function increment() {
  count++;
  // manually find and update ONLY the count element
  document.getElementById('count').textContent = 'Count: ' + count;
}
</code></pre>
<p>This works, but you are responsible for tracking exactly which elements to update. In large applications with hundreds of elements, this becomes very hard to manage and error-prone.</p>
<hr>
<h2>How React Works — The Virtual DOM</h2>
<p>React introduces a <strong>Virtual DOM</strong> — a lightweight JavaScript copy of the real DOM that lives in memory.</p>
<p>When state changes in React:</p>
<ol>
<li>React creates a <strong>new Virtual DOM tree</strong> representing what the UI should look like</li>
<li>React <strong>compares</strong> the new tree with the previous tree (this is called <strong>diffing</strong>)</li>
<li>React figures out the <strong>minimum number of changes</strong> needed</li>
<li>React updates <strong>only those changed parts</strong> in the real DOM</li>
</ol>
<p>This comparison and update process is called <strong>Reconciliation</strong>.</p>
<pre><code>State changes
     │
     ▼
New Virtual DOM created
     │
     ▼
Diffing — compare new vs old Virtual DOM
     │
     ▼
Find the minimum changes needed
     │
     ▼
Update only those parts in the real DOM
</code></pre>
<hr>
<h2>Same Example in React</h2>
<pre><code class="language-jsx">import { useState } from 'react';

function App() {
  const [count, setCount] = useState(0);

  return (
    &lt;div&gt;
      &lt;h1&gt;Hello&lt;/h1&gt;                    {/* never changes */}
      &lt;p&gt;Count: {count}&lt;/p&gt;             {/* changes on every click */}
      &lt;button onClick={() =&gt; setCount(count + 1)}&gt;Add&lt;/button&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<p>When the button is clicked:</p>
<ul>
<li>React creates a new Virtual DOM</li>
<li>Compares it to the previous one</li>
<li>Sees that <code>&lt;h1&gt;Hello&lt;/h1&gt;</code> is <strong>identical</strong> — skips it</li>
<li>Sees that <code>&lt;p&gt;Count: 1&lt;/p&gt;</code> is <strong>different</strong> — updates only that element in the real DOM</li>
<li><code>&lt;button&gt;</code> is also identical — skipped</li>
</ul>
<p>The <code>&lt;h1&gt;</code> and <code>&lt;button&gt;</code> are <strong>never touched</strong> in the real DOM even though <code>setCount</code> triggers a re-render.</p>
<hr>
<h2>The Diffing Algorithm</h2>
<p>React's diffing algorithm follows two main rules to keep comparisons fast.</p>
<hr>
<h3>Rule 1 — Different Element Types = Rebuild Everything</h3>
<p>If the element type changes (e.g., <code>&lt;div&gt;</code> becomes <code>&lt;span&gt;</code>), React tears down the old tree and builds a completely new one from scratch — including all children.</p>
<pre><code class="language-jsx">// Before
&lt;div&gt;
  &lt;p&gt;Hello&lt;/p&gt;
&lt;/div&gt;

// After — type changed from div to span
&lt;span&gt;
  &lt;p&gt;Hello&lt;/p&gt;
&lt;/span&gt;
</code></pre>
<p>React does not try to reuse the <code>&lt;div&gt;</code>. It destroys it and creates a new <code>&lt;span&gt;</code> with its children.</p>
<hr>
<h3>Rule 2 — Same Element Type = Update Only Changed Attributes</h3>
<p>If the element type is the same, React keeps the existing DOM node and only updates what changed.</p>
<pre><code class="language-jsx">// Before
&lt;p className="normal" style={{ color: 'black' }}&gt;Hello&lt;/p&gt;

// After
&lt;p className="highlight" style={{ color: 'red' }}&gt;Hello&lt;/p&gt;
</code></pre>
<p>React sees it is still a <code>&lt;p&gt;</code> — so it only updates <code>className</code> and <code>color</code>. The element itself stays in the DOM.</p>
<hr>
<h2>The <code>key</code> Prop — Helping React Identify List Items</h2>
<p>When rendering lists, React needs a way to identify which item is which between renders. Without <code>key</code>, React compares items by position — which causes bugs when items are reordered or removed.</p>
<h3>Without <code>key</code> — React compares by position</h3>
<pre><code class="language-jsx">// Before
&lt;ul&gt;
  &lt;li&gt;Apple&lt;/li&gt;   {/* position 0 */}
  &lt;li&gt;Banana&lt;/li&gt;  {/* position 1 */}
  &lt;li&gt;Mango&lt;/li&gt;   {/* position 2 */}
&lt;/ul&gt;

// After — "Apple" removed
&lt;ul&gt;
  &lt;li&gt;Banana&lt;/li&gt;  {/* now at position 0 — React thinks this changed */}
  &lt;li&gt;Mango&lt;/li&gt;   {/* now at position 1 — React thinks this changed too */}
&lt;/ul&gt;
</code></pre>
<p>React sees that positions 0 and 1 "changed" and re-renders both — even though only Apple was removed. This is wasteful and can also cause incorrect UI in complex components.</p>
<hr>
<h3>With <code>key</code> — React identifies each item by ID</h3>
<pre><code class="language-jsx">const fruits = [
  { id: 1, name: 'Apple' },
  { id: 2, name: 'Banana' },
  { id: 3, name: 'Mango' },
];

&lt;ul&gt;
  {fruits.map(fruit =&gt; (
    &lt;li key={fruit.id}&gt;{fruit.name}&lt;/li&gt;
  ))}
&lt;/ul&gt;
</code></pre>
<p>Now when Apple is removed, React knows exactly which element to remove using the <code>key</code>. Banana and Mango are untouched.</p>
<blockquote>
<p>Always use a <strong>stable unique ID</strong> from your data as the key. Using <code>index</code> as a key is fine for static lists but causes bugs if the list is reordered or filtered.</p>
</blockquote>
<hr>
<h2>Virtual DOM vs Real DOM — Summary</h2>

  | Real DOM | Virtual DOM
-- | -- | --
What it is | Actual browser elements | JavaScript object in memory
Speed | Slow to update | Fast to compare
Who updates it | You (in plain JS) or React (after diffing) | React (on every state change)
What gets updated | Whatever you tell it | Only what actually changed


<hr>
<h2>Full Picture — Plain JS vs React</h2>
<pre><code>PLAIN HTML + JS
──────────────────────────────────────
User clicks button
       │
       ▼
Your code runs document.getElementById(...)
       │
       ▼
Browser updates that specific element
(you decide what to update — manual work)


REACT
──────────────────────────────────────
User clicks button → setCount called
       │
       ▼
React creates new Virtual DOM
       │
       ▼
Diffing — compares new vs old Virtual DOM
       │
       ▼
Only changed nodes updated in real DOM
(React decides what to update — automatic)
</code></pre>
<hr>
<h2>Key Takeaways</h2>
<ul>
<li>The <strong>Virtual DOM</strong> is a fast, in-memory copy of the real DOM</li>
<li><strong>Reconciliation</strong> is the process of syncing the Virtual DOM changes to the real DOM</li>
<li>The <strong>diffing algorithm</strong> compares old and new Virtual DOM trees to find the minimum changes needed</li>
<li>Different element types cause a <strong>full rebuild</strong>; same types cause <strong>partial updates</strong></li>
<li>The <code>key</code> prop helps React correctly identify list items so it only updates what actually changed</li>
</ul>
<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/state-complete.md">State — Complete Guide</a> · <a href="https://claude.ai/chat/jsx-attributes-expressions.md">JSX Attributes &amp; Expressions</a></em></p></body></html><!--EndFragment-->
</body>
</html># React Reconciliation & the Diffing Algorithm

---
