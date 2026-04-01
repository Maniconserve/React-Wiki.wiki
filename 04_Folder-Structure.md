
</html>
</body>
<!--StartFragment--><html><head></head><body><h1>React Project Structure — Developer Wiki</h1>
<body>
<p>A guide to understanding the folder and file structure of a standard React application (created with <code>create-react-app</code>).</p>
<hr>
<h2>📁 Project Root Overview</h2>
<pre><code>my-react-app/
├── node_modules/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── index.js
│   ├── index.css
│   ├── App.js
│   ├── App.css
│   └── reportWebVitals.js
├── package.json
└── package-lock.json
</code></pre>
<hr>
<h2>📦 <code>node_modules/</code></h2>
<p>Contains all the <strong>third-party libraries and dependencies</strong> your project needs to run — things like <code>react</code>, <code>react-dom</code>, <code>babel</code>, and more.</p>
<blockquote>
<p><strong>Important:</strong> You should <strong>never commit <code>node_modules/</code> to Git</strong>. It is listed in <code>.gitignore</code> by default because it can contain thousands of files and is very large.</p>
</blockquote>
<p>Anyone cloning your project can recreate it by running:</p>
<pre><code class="language-bash">npm install
</code></pre>
<p>This reads <code>package.json</code> and installs everything automatically.</p>
<hr>
<h2>🌐 <code>public/</code></h2>
<p>This folder holds <strong>static assets</strong> — files that do not need any processing or transformation before being served to the browser.</p>
<h3><code>index.html</code></h3>
<p>The single HTML page that serves as the entry point for your React app. React mounts the entire application inside the <code>&lt;div id="root"&gt;</code> element here.</p>
<h3><code>manifest.json</code></h3>
<p>A configuration file for <strong>Progressive Web App (PWA)</strong> settings. You can define:</p>
<ul>
<li>App name and short name</li>
<li>Theme and background colors</li>
<li>Icons for home screen installation</li>
</ul>
<p>Example:</p>
<pre><code class="language-json">{
  "short_name": "MyApp",
  "name": "My React Application",
  "theme_color": "#000000",
  "background_color": "#ffffff"
}
</code></pre>
<h3><code>robots.txt</code></h3>
<p>Tells search engine crawlers (like Googlebot) which pages or files they are <strong>allowed or not allowed</strong> to index.</p>
<pre><code class="language-txt">User-agent: *
Disallow: /admin        # Search engines will NOT index /admin
Allow: /                # Search engines CAN index everything else
</code></pre>
<hr>
<h2>⚙️ <code>src/</code> (Source)</h2>
<p>This is where all your <strong>application code</strong> lives. Files here are written in JSX (HTML-like syntax inside JavaScript), which needs to be <strong>processed and compiled</strong> by Babel before the browser can understand it.</p>
<h3><code>index.js</code></h3>
<p>The JavaScript <strong>entry point</strong> of your app. It connects the React component tree to the <code>index.html</code> file by rendering the root <code>&lt;App /&gt;</code> component into the DOM.</p>
<h3><code>index.css</code></h3>
<p>Global styles that apply across your entire application.</p>
<h3><code>App.js</code> / Component files</h3>
<p>Each React <strong>component</strong> typically has two files:</p>
<ul>
<li>A <code>.js</code> file — contains the component logic and JSX structure (HTML + JavaScript)</li>
<li>A <code>.css</code> file — contains styles specific to that component</li>
</ul>
<blockquote>
<p>Think of each component as a self-contained unit of UI with its own HTML, CSS, and JavaScript.</p>
</blockquote>
<h3><code>reportWebVitals.js</code></h3>
<p>Used to <strong>measure and report performance metrics</strong> of your web app (e.g., page load time, interactivity, layout stability). You can log results to the console or send them to an analytics service.</p>
<hr>
<h2>📋 <code>package.json</code></h2>
<p>The <strong>central configuration file</strong> for your project. It describes:</p>
<h3>1. Dependencies</h3>
<p>Lists all the libraries your project needs. When someone clones your repo and runs <code>npm install</code>, npm reads this file to install the correct packages.</p>
<pre><code class="language-json">{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
</code></pre>
<h3>2. Scripts</h3>
<p>Defines <strong>shortcut commands</strong> you can run with <code>npm run &lt;script-name&gt;</code>.</p>
<pre><code class="language-json">{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "runmyjs": "node ./index.js"
  }
}
</code></pre>
<p>Running <code>npm run runmyjs</code> will look up <code>"runmyjs"</code> in the <code>scripts</code> section and execute <code>node ./index.js</code>.</p>
<hr>
<h2>🔒 <code>package-lock.json</code></h2>
<p>Records the <strong>exact version</strong> of every package (and its sub-dependencies) that was installed. This ensures every developer on the team gets the same dependency tree.</p>
<hr>
<h2>🔢 Version Syntax in <code>package.json</code></h2>
<p>npm uses semantic versioning: <strong>MAJOR.MINOR.PATCH</strong> (e.g., <code>18.2.3</code>)</p>

Symbol | Example | Meaning
-- | -- | --
^ (caret) | ^18.2.0 | Install latest version where minor ≥ 2 (e.g., 18.3.0 is OK, but 19.0.0 is not)
~ (tilde) | ~18.2.3 | Install latest version where patch ≥ 3 (e.g., 18.2.5 is OK, but 18.3.0 is not)
No symbol | 18.2.0 | Install exactly this version


<blockquote>
<p>When <code>package-lock.json</code> is present, <code>npm install</code> will always install the <strong>exact versions</strong> recorded in it, regardless of what ranges are specified in <code>package.json</code>. This guarantees consistency across all environments.</p>
</blockquote>
<hr>
<h2>🔄 Summary Diagram</h2>
<pre><code>Browser
  └── public/index.html         ← Static entry point
        └── src/index.js        ← React entry point (processed by Babel)
              └── App.js        ← Root component
                    └── Other Components...

npm install
  └── reads package.json / package-lock.json
        └── downloads to node_modules/
</code></pre>
<hr>
<p><em>Last updated for React 18 / Create React App</em></p></body></html><!--EndFragment-->
