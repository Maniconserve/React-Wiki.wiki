# Props Drilling & useContext

---

## What is Props Drilling?

Props drilling is when you pass data through multiple layers of components just to get it to a deeply nested child — even though the middle components don't need that data at all.

```
App (has user data)
 └── Layout (doesn't need user — just passes it down)
       └── Sidebar (doesn't need user — just passes it down)
             └── UserProfile (finally uses user)
```

Every component in the chain has to receive and forward the prop, even if it has no use for it.

---

## Props Drilling — Example

```jsx
// App.js — has the data
function App() {
  const user = { name: 'Arjun', role: 'Admin' };

  return <Layout user={user} />;
}

// Layout — doesn't use user, just passes it down
function Layout({ user }) {
  return <Sidebar user={user} />;
}

// Sidebar — doesn't use user, just passes it down
function Sidebar({ user }) {
  return <UserProfile user={user} />;
}

// UserProfile — the only one that actually needs user
function UserProfile({ user }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>Role: {user.role}</p>
    </div>
  );
}
```

`Layout` and `Sidebar` have nothing to do with `user` — they are just middlemen passing it along. This is props drilling.

**Problems:**
- Messy — every component in between must accept and forward the prop
- Hard to maintain — if the data shape changes, you update every layer
- Gets worse as the app grows deeper

---

## The Solution — React Context + useContext

**Context** lets you put data in a central place and access it from any component in the tree — without passing it through every level.

Think of it like a global variable — but safe, scoped, and React-aware.

```
App (provides user via Context)
 └── Layout (reads nothing from context — ignores it)
       └── Sidebar (reads nothing — ignores it)
             └── UserProfile (reads user directly from Context)
```

---

## Setting Up Context — 3 Steps

---

### Step 1 — Create the Context

Usually done in a separate file.

```jsx
// context/UserContext.js
import { createContext } from 'react';

const UserContext = createContext(null); // null is the default value

export default UserContext;
```

---

### Step 2 — Provide the Context (wrap with Provider)

Wrap the part of the tree that needs access to the data with a `<Context.Provider>`. Any component inside it can read the value.

```jsx
// App.js
import UserContext from './context/UserContext';

function App() {
  const user = { name: 'Arjun', role: 'Admin' };

  return (
    <UserContext.Provider value={user}>
      <Layout />   {/* no prop passed — Context handles it */}
    </UserContext.Provider>
  );
}
```

---

### Step 3 — Consume the Context (useContext)

Any component inside the Provider can read the value directly using `useContext` — no matter how deep it is.

```jsx
// UserProfile.jsx
import { useContext } from 'react';
import UserContext from './context/UserContext';

function UserProfile() {
  const user = useContext(UserContext); // reads directly from Context

  return (
    <div>
      <h2>{user.name}</h2>
      <p>Role: {user.role}</p>
    </div>
  );
}
```

`Layout` and `Sidebar` no longer need to know about `user` at all.

```jsx
// Layout and Sidebar — clean, no user prop
function Layout() {
  return <Sidebar />;
}

function Sidebar() {
  return <UserProfile />;
}
```

---

## Side-by-Side Comparison

```jsx
// ─── PROPS DRILLING ───────────────────────────────────────

function App() {
  const user = { name: 'Arjun', role: 'Admin' };
  return <Layout user={user} />;
}
function Layout({ user }) { return <Sidebar user={user} />; }
function Sidebar({ user }) { return <UserProfile user={user} />; }
function UserProfile({ user }) {
  return <h2>{user.name} — {user.role}</h2>;
}


// ─── useContext ────────────────────────────────────────────

// context/UserContext.js
const UserContext = createContext(null);

// App.js
function App() {
  const user = { name: 'Arjun', role: 'Admin' };
  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}
function Layout()  { return <Sidebar />; }       // clean
function Sidebar() { return <UserProfile />; }   // clean
function UserProfile() {
  const user = useContext(UserContext);
  return <h2>{user.name} — {user.role}</h2>;
}
```

---

## Context with State — Making it Dynamic

Context really shines when combined with `useState` so the value can change and all consumers update automatically.

```jsx
// context/ThemeContext.js
import { createContext, useState } from 'react';

const ThemeContext = createContext();

// It is common to export a Provider wrapper component
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  function toggleTheme() {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export default ThemeContext;
```

```jsx
// App.js
import { ThemeProvider } from './context/ThemeContext';

function App() {
  return (
    <ThemeProvider>
      <Page />
    </ThemeProvider>
  );
}
```

```jsx
// Any deeply nested component
import { useContext } from 'react';
import ThemeContext from './context/ThemeContext';

function Navbar() {
  const { theme, toggleTheme } = useContext(ThemeContext);

  return (
    <nav style={{ background: theme === 'light' ? '#fff' : '#333' }}>
      <p>Current theme: {theme}</p>
      <button onClick={toggleTheme}>Toggle Theme</button>
    </nav>
  );
}
```

When `toggleTheme` is called, every component using `useContext(ThemeContext)` re-renders automatically with the new value.

---

## Multiple Contexts

You can have as many contexts as you need — one for user, one for theme, one for language, etc.

```jsx
function App() {
  return (
    <UserContext.Provider value={user}>
      <ThemeContext.Provider value={theme}>
        <LanguageContext.Provider value={lang}>
          <Layout />
        </LanguageContext.Provider>
      </ThemeContext.Provider>
    </UserContext.Provider>
  );
}
```

```jsx
// A component can consume multiple contexts
function Dashboard() {
  const user   = useContext(UserContext);
  const theme  = useContext(ThemeContext);
  const lang   = useContext(LanguageContext);

  return <div>...</div>;
}
```

---

## Folder Structure

```
src/
  context/
    UserContext.js
    ThemeContext.js
    LanguageContext.js
  components/
  pages/
  App.js
```

---

## When to Use Context vs Props

| Situation | Use |
|---|---|
| Data needed by 1–2 levels deep | Props — simple and clear |
| Data needed by many deeply nested components | Context |
| Global data — user, theme, language, auth | Context |
| Component-specific data | Props |

> Context is not a replacement for all props. For data that only goes one or two levels deep, props are simpler and easier to trace. Use Context for truly global or widely shared data.

---

## Quick Reference

| Step | Code |
|---|---|
| Create context | `const MyContext = createContext(defaultValue)` |
| Provide value | `<MyContext.Provider value={data}>` wrapping children |
| Consume in any child | `const data = useContext(MyContext)` |
| With state | Put `useState` inside Provider, pass state + setter as value |
| Multiple contexts | Nest multiple Providers in App |

---