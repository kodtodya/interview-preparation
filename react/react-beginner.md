# React Interview Questions — Beginner

---

## Core Concepts

### 1. What is React and what problem does it solve?

**Answer:**
React is a **declarative, component-based JavaScript library** for building user interfaces, developed by Meta. It solves the problem of efficiently updating the DOM when application state changes.

Key characteristics:
- **Declarative** — describe *what* the UI should look like; React figures out *how* to update the DOM
- **Component-based** — UIs are built from small, reusable, self-contained pieces
- **Virtual DOM** — diffs in-memory representation against the real DOM; updates only what changed
- **Unidirectional data flow** — data flows down via props; events flow up via callbacks

---

### 2. What is the Virtual DOM and how does it work?

**Answer:**
The Virtual DOM (VDOM) is an in-memory JavaScript representation of the real DOM.

**How it works:**
1. State changes → React builds a new VDOM tree
2. React **diffs** (reconciles) the new tree against the previous one
3. Only the changed nodes are applied to the real DOM (**patching**)

```
State Change → New VDOM → Diff (Reconciliation) → Patch Real DOM
```

This batching and minimization of DOM operations makes React fast, because direct DOM manipulation is expensive.

---

### 3. What is JSX?

**Answer:**
JSX (JavaScript XML) is a syntax extension that lets you write HTML-like markup inside JavaScript. It is compiled by Babel to `React.createElement()` calls.

```jsx
// JSX
const element = <h1 className="title">Hello, {name}!</h1>;

// Compiles to
const element = React.createElement(
  'h1',
  { className: 'title' },
  `Hello, ${name}!`
);
```

JSX rules:
- Must return a single root element (wrap siblings in `<>...</>` or a `<div>`)
- Use `className` instead of `class`, `htmlFor` instead of `for`
- Close all tags — `<img />`, `<input />`
- JavaScript expressions go inside `{}`

---

### 4. What is a component in React?

**Answer:**
A component is a reusable, self-contained unit of UI. React has two kinds:

**Function Component (modern, preferred):**
```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

**Class Component (legacy):**
```jsx
class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

Both accept **props** as input and return JSX. Function components with Hooks are the modern standard.

---

### 5. What are props?

**Answer:**
Props (properties) are **read-only inputs** passed from a parent component to a child component. They allow components to be dynamic and reusable.

```jsx
// Parent
function App() {
  return <UserCard name="Alice" age={30} isAdmin={true} />;
}

// Child
function UserCard({ name, age, isAdmin }) {
  return (
    <div>
      <p>{name} ({age})</p>
      {isAdmin && <span>Admin</span>}
    </div>
  );
}
```

Props flow **down** (parent → child). A child cannot modify its own props.

---

### 6. What is state in React?

**Answer:**
State is **mutable data managed inside a component**. When state changes, React re-renders the component.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); // initial value: 0

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

Key rules:
- Never mutate state directly — always use the setter function
- State updates may be **asynchronous** and **batched**
- Each component instance has its own isolated state

---

### 7. What is the difference between props and state?

**Answer:**

| | Props | State |
|--|-------|-------|
| Who manages it | Parent component | The component itself |
| Mutable | No (read-only) | Yes (via setter) |
| Triggers re-render | Yes (when parent re-renders) | Yes (when setter called) |
| Use case | Configure/customize a component | Track internal dynamic data |

Simple rule: **props are like function arguments; state is like local variables.**

---

### 8. What is the `useState` Hook?

**Answer:**
`useState` is a Hook that adds local state to a function component.

```jsx
const [state, setState] = useState(initialValue);
```

- `state` — the current value
- `setState` — function to update it (triggers re-render)
- `initialValue` — can be a value or a function (lazy initialization)

```jsx
// Functional update (safe when new state depends on old state)
setCount(prev => prev + 1);

// Lazy initialization (runs only once)
const [data, setData] = useState(() => expensiveComputation());
```

---

### 9. What is the `useEffect` Hook?

**Answer:**
`useEffect` lets you run **side effects** (data fetching, subscriptions, DOM manipulation) after rendering.

```jsx
useEffect(() => {
  // side effect
  const subscription = subscribe(userId);

  // cleanup (runs before next effect or on unmount)
  return () => subscription.unsubscribe();
}, [userId]); // dependency array
```

| Dependency array | When effect runs |
|-----------------|-----------------|
| Omitted | After every render |
| `[]` | Once, after first render (mount) |
| `[dep1, dep2]` | After render where `dep1` or `dep2` changed |

---

### 10. What are the Rules of Hooks?

**Answer:**
React enforces two rules for Hooks:

1. **Call Hooks only at the top level** — never inside loops, conditions, or nested functions
2. **Call Hooks only from React functions** — function components or custom Hooks

```jsx
// ❌ WRONG — Hook inside condition
if (isLoggedIn) {
  const [user, setUser] = useState(null); // violates rule 1
}

// ✅ CORRECT
const [user, setUser] = useState(null);
if (isLoggedIn) {
  // use `user` here
}
```

These rules ensure the Hook call order is consistent across renders (React relies on call order to associate state with the correct Hook).

---

## Component Lifecycle

### 11. What is the React component lifecycle?

**Answer:**
In function components with Hooks, the lifecycle maps to `useEffect` patterns:

| Class lifecycle method | Hooks equivalent |
|-----------------------|-----------------|
| `componentDidMount` | `useEffect(() => { ... }, [])` |
| `componentDidUpdate` | `useEffect(() => { ... }, [dep])` |
| `componentWillUnmount` | `useEffect(() => { return () => cleanup(); }, [])` |

```jsx
function Component() {
  useEffect(() => {
    console.log('Mounted');
    return () => console.log('Unmounted'); // cleanup
  }, []);

  useEffect(() => {
    console.log('userId changed:', userId);
  }, [userId]);
}
```

---

### 12. What is conditional rendering?

**Answer:**
Conditional rendering shows different UI based on state or props.

```jsx
function Dashboard({ isLoggedIn, user }) {
  // if/else
  if (!isLoggedIn) return <Login />;

  return (
    <div>
      {/* ternary */}
      {user.isAdmin ? <AdminPanel /> : <UserPanel />}

      {/* short-circuit (render only if truthy) */}
      {user.notifications.length > 0 && <NotificationBadge />}
    </div>
  );
}
```

Avoid using `0` in short-circuit expressions — `{count && <Comp />}` renders `0` when `count` is 0. Use `{count > 0 && <Comp />}` instead.

---

### 13. How do you render a list in React?

**Answer:**
Use `Array.map()` to transform data arrays into JSX elements.

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name} — {user.email}
        </li>
      ))}
    </ul>
  );
}
```

The `key` prop is **required** and must be a stable, unique identifier (prefer entity ID over array index). Keys help React identify which items changed, were added, or removed.

---

### 14. What is the `key` prop and why is it important?

**Answer:**
`key` is a special React prop that helps the reconciler identify list items across re-renders.

```jsx
// ❌ Avoid — index as key causes bugs with reordering/deletion
{items.map((item, index) => <Item key={index} {...item} />)}

// ✅ Prefer — stable, unique ID
{items.map(item => <Item key={item.id} {...item} />)}
```

Without proper keys, React may:
- Re-render items unnecessarily
- Corrupt component state during list mutations
- Produce incorrect animations and focus behavior

---

### 15. What are React Fragments?

**Answer:**
Fragments let you group multiple elements without adding an extra DOM node.

```jsx
// Verbose syntax
function Table() {
  return (
    <React.Fragment>
      <td>Cell 1</td>
      <td>Cell 2</td>
    </React.Fragment>
  );
}

// Short syntax (cannot use key prop)
function Table() {
  return (
    <>
      <td>Cell 1</td>
      <td>Cell 2</td>
    </>
  );
}
```

Use the verbose form (`<React.Fragment key={...}>`) when you need `key` on list items that return multiple elements.

---

## Events & Forms

### 16. How do you handle events in React?

**Answer:**
React uses **synthetic events** — cross-browser wrappers around native DOM events.

```jsx
function Button() {
  function handleClick(event) {
    event.preventDefault(); // works as expected
    console.log('Clicked!', event.target);
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

Key differences from HTML:
- Event names are **camelCase** (`onClick`, `onChange`, `onSubmit`)
- Pass a function reference, not a string: `onClick={handleClick}` not `onclick="handleClick()"`
- `event.preventDefault()` works normally

---

### 17. What is a controlled component?

**Answer:**
A controlled component is a form element whose value is **controlled by React state**.

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  function handleSubmit(e) {
    e.preventDefault();
    login(email, password);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
      />
      <input
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
      />
      <button type="submit">Login</button>
    </form>
  );
}
```

The input value is always the state value — React is the "single source of truth".

---

### 18. What is an uncontrolled component?

**Answer:**
An uncontrolled component stores form data in the DOM itself, accessed via a **ref**.

```jsx
function FileUploadForm() {
  const fileInputRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    const file = fileInputRef.current.files[0];
    uploadFile(file);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="file" ref={fileInputRef} />
      <button type="submit">Upload</button>
    </form>
  );
}
```

| | Controlled | Uncontrolled |
|--|-----------|-------------|
| Data in | React state | DOM |
| Access data | `state` variable | `ref.current.value` |
| Validation | Easy | Harder |
| Use case | Most forms | File inputs, third-party integrations |

---

## Hooks Deep Dive

### 19. What is `useRef`?

**Answer:**
`useRef` returns a mutable `{ current: value }` object that persists across renders **without triggering a re-render**.

**Two main use cases:**

**1. Accessing DOM elements:**
```jsx
function FocusInput() {
  const inputRef = useRef(null);

  function focusIt() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focusIt}>Focus</button>
    </>
  );
}
```

**2. Storing mutable values without re-rendering:**
```jsx
const renderCount = useRef(0);
renderCount.current += 1; // doesn't trigger re-render
```

---

### 20. What is `useContext`?

**Answer:**
`useContext` lets you consume a React context — a way to share values across the component tree without prop drilling.

```jsx
// 1. Create context
const ThemeContext = createContext('light');

// 2. Provide it
function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Header />
    </ThemeContext.Provider>
  );
}

// 3. Consume it (anywhere in the tree)
function Header() {
  const theme = useContext(ThemeContext);
  return <nav className={theme}>Nav</nav>;
}
```

Context re-renders all consumers when the value changes — use carefully for frequently changing values.

---

### 21. What is `useReducer`?

**Answer:**
`useReducer` is an alternative to `useState` for complex state logic — similar to Redux but local to a component.

```jsx
const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset':     return initialState;
    default: throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </>
  );
}
```

Prefer `useReducer` when: state has multiple sub-values, next state depends on previous, or state transitions are complex.

---

### 22. What is prop drilling and how do you avoid it?

**Answer:**
Prop drilling is passing props through multiple intermediate components that don't use them, just to reach a deeply nested child.

```jsx
// Prop drilling — B and C don't use `user`, just pass it down
<A user={user}>
  <B user={user}>
    <C user={user}>
      <D user={user} /> {/* only D needs it */}
    </C>
  </B>
</A>
```

**Solutions:**
- **React Context** — share values without threading them through every level
- **Component composition** — pass components as props or children
- **State management libraries** — Zustand, Redux, Jotai for app-wide state

---

## Styling & Patterns

### 23. How do you style React components?

**Answer:**

| Method | Syntax | Scope | Notes |
|--------|--------|-------|-------|
| Plain CSS | `className="btn"` | Global | Simplest; risk of name collisions |
| CSS Modules | `styles.btn` | Local | Scoped by default |
| Inline styles | `style={{ color: 'red' }}` | Inline | Use for dynamic values only |
| CSS-in-JS | `styled.div` (Emotion/SC) | Scoped | Powerful; runtime overhead |
| Tailwind CSS | `className="flex gap-2"` | Utility | No context switching |

```jsx
// CSS Modules
import styles from './Button.module.css';

function Button({ label }) {
  return <button className={styles.primary}>{label}</button>;
}
```

---

### 24. What is the `children` prop?

**Answer:**
`children` is a special prop that represents the content between a component's opening and closing tags.

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
    </div>
  );
}

// Usage
<Card title="Profile">
  <Avatar />
  <UserInfo />
</Card>
```

`children` enables **composition** — wrapping components without knowing their content in advance. It can be any valid React node: string, element, array, or a render function.

---

### 25. What is `React.memo`?

**Answer:**
`React.memo` is a higher-order component that memoizes a component — it skips re-rendering if props have not shallowly changed.

```jsx
const ExpensiveList = React.memo(function ExpensiveList({ items }) {
  console.log('Rendering list...');
  return <ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>;
});

// Parent re-renders don't cause ExpensiveList to re-render
// unless `items` reference changes
```

Use it when:
- A component renders often due to parent re-renders
- The component is expensive to render
- Props rarely change

Don't wrap everything — the comparison itself has a cost.

---

## Component Patterns

### 26. What is lifting state up?

**Answer:**
When two sibling components need to share state, you **lift the state** to their closest common ancestor and pass it down via props.

```jsx
function Parent() {
  const [value, setValue] = useState('');

  return (
    <div>
      <InputA value={value} onChange={setValue} />
      <DisplayB value={value} />
    </div>
  );
}

function InputA({ value, onChange }) {
  return <input value={value} onChange={e => onChange(e.target.value)} />;
}

function DisplayB({ value }) {
  return <p>You typed: {value}</p>;
}
```

---

### 27. What is component composition?

**Answer:**
Composition is the pattern of building complex UIs by combining simpler components — React's preferred approach over inheritance.

```jsx
// Slot pattern via children
function Layout({ sidebar, children }) {
  return (
    <div className="layout">
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

// Usage
<Layout sidebar={<Navigation />}>
  <ArticleFeed />
</Layout>
```

Favour composition over component inheritance — React component inheritance is rarely needed or recommended.

---

### 28. What is a custom Hook?

**Answer:**
A custom Hook is a JavaScript function whose name starts with `use` and that calls other Hooks. It extracts reusable stateful logic from components.

```jsx
// Custom Hook
function useWindowSize() {
  const [size, setSize] = useState({ width: window.innerWidth, height: window.innerHeight });

  useEffect(() => {
    const handler = () => setSize({ width: window.innerWidth, height: window.innerHeight });
    window.addEventListener('resize', handler);
    return () => window.removeEventListener('resize', handler);
  }, []);

  return size;
}

// Usage
function Component() {
  const { width, height } = useWindowSize();
  return <p>{width} x {height}</p>;
}
```

Custom Hooks are the modern replacement for patterns like higher-order components and render props.

---

## Performance

### 29. What is `useMemo`?

**Answer:**
`useMemo` memoizes the result of an expensive computation — it recalculates only when dependencies change.

```jsx
const sortedList = useMemo(() => {
  return [...items].sort((a, b) => a.name.localeCompare(b.name));
}, [items]); // recalculates only when `items` changes
```

Use `useMemo` when:
- The computation is genuinely expensive (sorting/filtering large arrays)
- The result is used in rendering or passed to `React.memo` children

Don't overuse — the memoization itself has memory and bookkeeping costs.

---

### 30. What is `useCallback`?

**Answer:**
`useCallback` memoizes a function reference — it returns the same function instance unless dependencies change.

```jsx
const handleClick = useCallback(() => {
  doSomethingWith(userId);
}, [userId]); // new function only when `userId` changes
```

Primary use case: passing callbacks to `React.memo`-ized child components to prevent unnecessary re-renders.

```jsx
// Without useCallback — new function on every render → child always re-renders
<ExpensiveChild onClick={() => doSomething(id)} />

// With useCallback — stable reference → child skips re-render
const handleClick = useCallback(() => doSomething(id), [id]);
<ExpensiveChild onClick={handleClick} />
```

---

## Error Handling & Portals

### 31. What is an Error Boundary?

**Answer:**
An Error Boundary is a class component that catches JavaScript errors in its child component tree, logs them, and displays a fallback UI instead of a crashed screen.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    logErrorToService(error, info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <PaymentForm />
</ErrorBoundary>
```

Error Boundaries do **not** catch errors in event handlers, async code, or server-side rendering.

---

### 32. What is `React.lazy` and `Suspense`?

**Answer:**
`React.lazy` enables **code splitting** — loading components on demand instead of in the initial bundle.

```jsx
import { lazy, Suspense } from 'react';

// Component loaded only when it's first rendered
const Dashboard = lazy(() => import('./Dashboard'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Dashboard />
    </Suspense>
  );
}
```

`Suspense` shows the fallback while the lazy component loads. This reduces the initial bundle size and improves Time to Interactive.

---

### 33. What is a Portal?

**Answer:**
A Portal renders a child component into a DOM node **outside** the parent component's DOM hierarchy.

```jsx
import { createPortal } from 'react-dom';

function Modal({ children, isOpen }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="modal-overlay">
      <div className="modal-content">{children}</div>
    </div>,
    document.getElementById('modal-root') // renders here, outside root
  );
}
```

Use cases: modals, tooltips, dropdowns — anything that needs to appear above the normal stacking context or outside overflow-hidden containers.

---

## Miscellaneous

### 34. What is `StrictMode`?

**Answer:**
`React.StrictMode` is a development-only wrapper that helps identify potential problems:

- Detects unexpected side effects (mounts components twice to expose impure renders)
- Warns about deprecated APIs
- Verifies Hooks rules

```jsx
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

Has **no effect in production** — the double-invoke behavior only occurs in development mode.

---

### 35. What is reconciliation?

**Answer:**
Reconciliation is React's algorithm for diffing two VDOM trees to determine the minimal set of DOM changes needed.

Key heuristics:
1. **Different types** — if the element type changes (e.g., `<div>` → `<span>`), tear down and rebuild the subtree
2. **Same type** — update only the changed attributes
3. **Lists** — use `key` to match elements across renders

```
Old tree:          New tree:
<ul>               <ul>
  <li key="A">  →    <li key="A">  (updated)
  <li key="B">  →    <li key="C">  (new — B removed)
```

---

### 36. What is the difference between `ReactDOM.render` and `ReactDOM.createRoot`?

**Answer:**

| | `ReactDOM.render` (legacy) | `createRoot` (React 18+) |
|--|--------------------------|------------------------|
| React version | < 18 | 18+ |
| Concurrent mode | No | Yes |
| Automatic batching | No | Yes |
| `startTransition` | No | Yes |

```jsx
// Legacy (React 17)
ReactDOM.render(<App />, document.getElementById('root'));

// Modern (React 18)
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

Migrate to `createRoot` to unlock React 18 concurrent features.

---

### 37. What is automatic batching in React 18?

**Answer:**
Batching groups multiple state updates into a single re-render for performance.

**Before React 18** — batching only worked inside React event handlers:
```jsx
// In a setTimeout — each setState triggers a separate re-render (React 17)
setTimeout(() => {
  setCount(c => c + 1); // re-render 1
  setFlag(f => !f);     // re-render 2
}, 1000);
```

**React 18** — batching works everywhere (timeouts, promises, native events):
```jsx
setTimeout(() => {
  setCount(c => c + 1);
  setFlag(f => !f);
  // Only ONE re-render (React 18 automatic batching)
}, 1000);
```

Use `flushSync` from `react-dom` to opt out of batching if needed.

---

### 38. What are the common React design patterns?

**Answer:**

| Pattern | Description | When to use |
|---------|-------------|-------------|
| **Container / Presentational** | Separate data-fetching from rendering | Testability, separation of concerns |
| **Compound Components** | Components that share implicit state | Tabs, Accordions, Dropdowns |
| **Render Props** | Share logic via a function-as-child | Cross-cutting concerns (pre-Hooks) |
| **Higher-Order Component (HOC)** | Wrap component to add behavior | Auth guards, analytics (pre-Hooks) |
| **Custom Hooks** | Extract reusable stateful logic | Any shared logic across components |
| **Provider Pattern** | Context + custom Hook for consumption | Global state, theming |

Custom Hooks have largely replaced HOCs and Render Props in modern React.

---

### 39. What is the difference between `useEffect` and `useLayoutEffect`?

**Answer:**

| | `useEffect` | `useLayoutEffect` |
|--|-------------|------------------|
| Timing | Fires **after** browser paint | Fires **before** browser paint (synchronous) |
| Use case | Data fetching, subscriptions | DOM measurements, preventing flicker |
| Performance impact | Non-blocking | Blocks paint — use sparingly |

```jsx
useLayoutEffect(() => {
  // Reads DOM layout and synchronously re-renders before paint
  const { height } = ref.current.getBoundingClientRect();
  setHeight(height);
}, []);
```

Default to `useEffect`. Use `useLayoutEffect` only when you see a visual flicker caused by a DOM measurement needing to complete before the browser paints.

---

### 40. What is the React Context API and when should you NOT use it?

**Answer:**
Context provides a way to pass data through the component tree without prop drilling.

```jsx
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const login = async (creds) => { /* ... */ };

  return (
    <AuthContext.Provider value={{ user, login }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  return useContext(AuthContext);
}
```

**When NOT to use Context:**
- For **frequently changing** values (every consumer re-renders on value change)
- As a replacement for a proper state manager in complex apps
- When prop drilling is only 1–2 levels deep (overkill)

For high-frequency state (e.g., mouse position, animation frames), prefer Zustand or Jotai.

---
