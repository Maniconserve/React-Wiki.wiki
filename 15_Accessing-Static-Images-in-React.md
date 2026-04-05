<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Accessing Static Images in React</h1>
<p>There are two places to store images in a React app, and each is accessed differently.</p>
<hr>
<h2>1. Images in the <code>public/</code> Folder</h2>
<p>Images placed in <code>public/</code> are served as-is — no processing, no import needed. Reference them using a path starting from <code>/</code>.</p>
<pre><code>public/
  logo.png
  banner.jpg
</code></pre>
<pre><code class="language-jsx">function App() {
  return (
    &lt;div&gt;
      &lt;img src="/logo.png" alt="Logo" /&gt;
      &lt;img src="/banner.jpg" alt="Banner" /&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<p>✅ Simple — no import needed.<br>
✅ Good for large files, favicons, and images referenced in <code>index.html</code>.<br>
❌ Not optimised or fingerprinted by the build process.<br>
❌ If the file is missing, you get a broken image at runtime — no error during build.</p>
<hr>
<h2>2. Images in the <code>src/</code> Folder</h2>
<p>Images placed inside <code>src/</code> must be <strong>imported</strong> like any other file. The build tool (Webpack) processes them, optimises them, and generates a unique filename.</p>
<pre><code>src/
  assets/
    logo.png
    banner.jpg
</code></pre>
<pre><code class="language-jsx">import logo from './assets/logo.png';
import banner from './assets/banner.jpg';

function App() {
  return (
    &lt;div&gt;
      &lt;img src={logo} alt="Logo" /&gt;
      &lt;img src={banner} alt="Banner" /&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<p>✅ Build-time error if the file is missing — caught early.<br>
✅ Webpack optimises and fingerprints the file (e.g. <code>logo.a3f2c1.png</code>) for caching.<br>
✅ Recommended for images used inside components.</p>
<hr>
<h2>Dynamic Image Path (from a variable)</h2>
<p>If the image path comes from a variable or prop, use <code>require()</code> for images inside <code>src/</code>.</p>
<pre><code class="language-jsx">function Avatar({ filename }) {
  return &lt;img src={require(`./assets/${filename}`)} alt="Avatar" /&gt;;
}

// Usage
&lt;Avatar filename="profile.png" /&gt;
</code></pre>
<p>Or if you have a list of images:</p>
<pre><code class="language-jsx">import cat from './assets/cat.png';
import dog from './assets/dog.png';
import bird from './assets/bird.png';

const animals = [
  { name: 'Cat',  image: cat },
  { name: 'Dog',  image: dog },
  { name: 'Bird', image: bird },
];

function AnimalList() {
  return (
    &lt;ul&gt;
      {animals.map(animal =&gt; (
        &lt;li key={animal.name}&gt;
          &lt;img src={animal.image} alt={animal.name} /&gt;
          &lt;p&gt;{animal.name}&lt;/p&gt;
        &lt;/li&gt;
      ))}
    &lt;/ul&gt;
  );
}
</code></pre>
<hr>
<h2>Which to Use?</h2>

Situation | Where to put the image
-- | --
Used inside a component | src/assets/ — import it
Referenced in index.html | public/
Favicon or manifest icon | public/
Large files (videos, PDFs) | public/
Image path is dynamic/unknown at build time | public/


<hr>
<p><em>Part of the React Project Wiki — see also: <a href="https://claude.ai/chat/react-project-structure.md">React Project Structure</a> · <a href="https://claude.ai/chat/component-styling.md">Component Styling</a></em></p></body></html><!--EndFragment-->
</body>
</html># Accessing Static Images in React

There are two places to store images in a React app, and each is accessed differently.

---

## 1. Images in the `public/` Folder

Images placed in `public/` are served as-is — no processing, no import needed. Reference them using a path starting from `/`.

```
public/
  logo.png
  banner.jpg
```

```jsx
function App() {
  return (
    <div>
      <img src="/logo.png" alt="Logo" />
      <img src="/banner.jpg" alt="Banner" />
    </div>
  );
}
```

✅ Simple — no import needed.  
✅ Good for large files, favicons, and images referenced in `index.html`.  
❌ Not optimised or fingerprinted by the build process.  
❌ If the file is missing, you get a broken image at runtime — no error during build.

---

## 2. Images in the `src/` Folder

Images placed inside `src/` must be **imported** like any other file. The build tool (Webpack) processes them, optimises them, and generates a unique filename.

```
src/
  assets/
    logo.png
    banner.jpg
```

```jsx
import logo from './assets/logo.png';
import banner from './assets/banner.jpg';

function App() {
  return (
    <div>
      <img src={logo} alt="Logo" />
      <img src={banner} alt="Banner" />
    </div>
  );
}
```

✅ Build-time error if the file is missing — caught early.  
✅ Webpack optimises and fingerprints the file (e.g. `logo.a3f2c1.png`) for caching.  
✅ Recommended for images used inside components.

---

## Dynamic Image Path (from a variable)

If the image path comes from a variable or prop, use `require()` for images inside `src/`.

```jsx
function Avatar({ filename }) {
  return <img src={require(`./assets/${filename}`)} alt="Avatar" />;
}

// Usage
<Avatar filename="profile.png" />
```

Or if you have a list of images:

```jsx
import cat from './assets/cat.png';
import dog from './assets/dog.png';
import bird from './assets/bird.png';

const animals = [
  { name: 'Cat',  image: cat },
  { name: 'Dog',  image: dog },
  { name: 'Bird', image: bird },
];

function AnimalList() {
  return (
    <ul>
      {animals.map(animal => (
        <li key={animal.name}>
          <img src={animal.image} alt={animal.name} />
          <p>{animal.name}</p>
        </li>
      ))}
    </ul>
  );
}
```

---

## Which to Use?

| Situation | Where to put the image |
|---|---|
| Used inside a component | `src/assets/` — import it |
| Referenced in `index.html` | `public/` |
| Favicon or manifest icon | `public/` |
| Large files (videos, PDFs) | `public/` |
| Image path is dynamic/unknown at build time | `public/` |

---

## Quick Reference

| Method | Syntax |
|---|---|
| `public/` folder | `<img src="/filename.png" />` |
| `src/` folder | `import img from './assets/img.png'` then `<img src={img} />` |
| Dynamic with `require` | `<img src={require('./assets/' + filename)} />` |

---

