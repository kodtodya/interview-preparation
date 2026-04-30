# React Interview Questions — Intermediate

---

## Performance Optimization

### 1. How does React's reconciliation algorithm (Fiber) work?

**Answer:**
React Fiber is the reimplemented reconciliation engine (React 16+). It breaks rendering work into small units that can be paused, resumed, or abandoned — enabling **concurrent rendering**.

Key concepts:
- **Work loop** — React processes a fiber (unit of work) at a time; can yield to the browser between fibers
- **Two phases**:
  - *Render phase* (interruptible) — build the work-in-progress fiber tree; no side effects
  - *Commit phase* (synchronous) — apply changes to the real DOM; run effects

```
State Change
  → Schedule work (priority-based)
  → Render phase: traverse fiber tree, compute new VDOM (interruptible)
  → Commit phase: mutate DOM, run useLayoutEffect, run useEffect
```

Priorities: `SyncLane` (user input) > `DefaultLane` (async) > `IdleLane` (background)

---

### 2. What is `startTransition` and when do you use it?

**Answer:**
`startTransition` marks a state update as **non-urgent** — React can interrupt it in favour of urgent updates (like typing).

```jsx
import { startTransition, useState } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  function handleChange(e) {
    // Urgent — update input immediately
    setQuery(e.target.value);

    // Non-urgent — can be deferred
    startTransition(() => {
      setResults(expensiveSearch(e.target.value));
    });
  }

  return (
    <>
      <input value={query} onChange={handleChange} />
      <ResultList items={results} />
    </>
  );
}
```

Use it for: search filtering, tab switching, route transitions — any UI update that can afford to lag slightly.

---

### 3. What is `useDeferredValue`?

**Answer:**
`useDeferredValue` defers updating a value until the browser is idle — similar to `startTransition` but for values you don't control (e.g., props).

```jsx
function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);

  // Renders with stale `deferredQuery` while urgent updates process
  const results = useMemo(
    () => expensiveSearch(deferredQuery),
    [deferredQuery]
  );

  return <ResultList items={results} />;
}
```

| | `startTransition` | `useDeferredValue` |
|--|------------------|--------------------|
| Controls | State updates | Values (props/state) |
| Use when | You own the setter | You receive the value as a prop |

---

### 4. How do you avoid unnecessary re-renders?

**Answer:**

| Technique | Tool | When |
|-----------|------|------|
| Memoize components | `React.memo` | Pure components with stable props |
| Memoize values | `useMemo` | Expensive computations |
| Memoize callbacks | `useCallback` | Callbacks passed to memo'd children |
| Defer non-urgent updates | `startTransition` | Search filters, tab switches |
| Split contexts | Multiple contexts | Avoid re-rendering all consumers |
| Move state down | Lift *less* | Keep state close to where it's used |

```jsx
// Bad: whole parent re-renders, child always re-renders
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <ExpensiveChild onAction={() => doSomething()} />
    </>
  );
}

// Good: stable callback via useCallback + memo'd child
const handleAction = useCallback(() => doSomething(), []);
<ExpensiveChild onAction={handleAction} />
```

---

### 5. What is the `useId` Hook?

**Answer:**
`useId` generates a stable, unique ID that is consistent between server and client renders — solving hydration mismatches.

```jsx
function FormField({ label }) {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} type="text" />
    </div>
  );
}
```

Do **not** use it for list keys — it generates a new ID per component instance, not per list item.

---

## State Management

### 6. What is the difference between local state, context, and external state managers?

**Answer:**

| | Local State (`useState`) | Context API | Zustand / Redux |
|--|--------------------------|-------------|-----------------|
| Scope | Single component | Subtree | App-wide |
| Re-renders | Only consumer | All consumers on change | Selective subscriptions |
| Dev tools | None | None | Redux DevTools / Zustand |
| Boilerplate | None | Low | Low–Medium |
| Best for | UI state (open/closed, form) | Theme, auth, locale | Complex shared state |

Rule of thumb: prefer local state → lift up → context → external manager (in that order).

---

### 7. How would you implement a global state store with Context + useReducer?

**Answer:**

```jsx
// store.jsx
const StoreContext = createContext(null);
const DispatchContext = createContext(null);

const initialState = { user: null, cart: [] };

function reducer(state, action) {
  switch (action.type) {
    case 'SET_USER': return { ...state, user: action.payload };
    case 'ADD_TO_CART': return { ...state, cart: [...state.cart, action.payload] };
    default: return state;
  }
}

export function StoreProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <StoreContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StoreContext.Provider>
  );
}

export const useStore = () => useContext(StoreContext);
export const useDispatch = () => useContext(DispatchContext);
```

Splitting state and dispatch into two contexts prevents components that only dispatch from re-rendering on state changes.

---

### 8. What is Zustand and how is it different from Redux?

**Answer:**

```jsx
// Zustand store
import { create } from 'zustand';

const useCartStore = create((set) => ({
  items: [],
  add: (item) => set((state) => ({ items: [...state.items, item] })),
  remove: (id) => set((state) => ({ items: state.items.filter(i => i.id !== id) })),
  total: () => useCartStore.getState().items.reduce((s, i) => s + i.price, 0),
}));

// Usage
function Cart() {
  const { items, remove } = useCartStore();
  return <ul>{items.map(i => <li key={i.id} onClick={() => remove(i.id)}>{i.name}</li>)}</ul>;
}
```

| | Zustand | Redux Toolkit |
|--|---------|--------------|
| Boilerplate | Minimal | Low (improved with RTK) |
| Middleware | Zustand middleware | Redux middleware |
| DevTools | ✅ | ✅ |
| Bundle size | ~1 KB | ~50 KB |
| Async | Built-in (just call async in actions) | `createAsyncThunk` |

---

## Advanced Hooks

### 9. How do you fetch data with `useEffect` correctly?

**Answer:**

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false; // prevent stale updates on fast userId changes

    async function fetchUser() {
      setLoading(true);
      setError(null);
      try {
        const data = await api.getUser(userId);
        if (!cancelled) setUser(data);
      } catch (err) {
        if (!cancelled) setError(err.message);
      } finally {
        if (!cancelled) setLoading(false);
      }
    }

    fetchUser();
    return () => { cancelled = true; }; // cleanup
  }, [userId]);

  if (loading) return <Spinner />;
  if (error) return <Error message={error} />;
  return <Profile user={user} />;
}
```

The `cancelled` flag prevents a **stale closure race condition** where a fast-changing `userId` could cause responses to arrive out of order.

---

### 10. What is React Query and why use it instead of raw `useEffect`?

**Answer:**
React Query (TanStack Query) is a data-fetching library that handles caching, background refetching, loading/error states, and stale-while-revalidate — replacing most `useEffect`-based fetch logic.

```jsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function UserProfile({ userId }) {
  const { data: user, isLoading, error } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => api.getUser(userId),
    staleTime: 5 * 60 * 1000, // 5 minutes
  });

  if (isLoading) return <Spinner />;
  if (error) return <Error />;
  return <Profile user={user} />;
}
```

| Feature | `useEffect` + `fetch` | React Query |
|---------|----------------------|-------------|
| Caching | Manual | Automatic |
| Background refetch | Manual | Built-in |
| Deduplication | Manual | Built-in |
| Loading / error state | Manual | Built-in |
| Pagination | Manual | Built-in |

---

### 11. What is the `useImperativeHandle` Hook?

**Answer:**
`useImperativeHandle` customizes the instance value exposed to parent components via a `ref`. Used with `forwardRef`.

```jsx
const FancyInput = forwardRef((props, ref) => {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => { inputRef.current.value = ''; },
  }));

  return <input ref={inputRef} {...props} />;
});

// Parent
const ref = useRef();
<FancyInput ref={ref} />
<button onClick={() => ref.current.focus()}>Focus</button>
<button onClick={() => ref.current.clear()}>Clear</button>
```

Exposes only a controlled API surface instead of the full DOM node.

---

### 12. What is `forwardRef`?

**Answer:**
`forwardRef` wraps a function component so that it can accept a `ref` and forward it to a DOM element or child component.

```jsx
const Input = forwardRef(function Input({ label, ...props }, ref) {
  return (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  );
});

// Parent can now access the inner <input> directly
const inputRef = useRef(null);
<Input ref={inputRef} label="Email" />
inputRef.current.focus();
```

---

## Patterns

### 13. What is the Compound Components pattern?

**Answer:**
Compound Components share implicit state between a parent and its children via Context — giving consumers a flexible, expressive API.

```jsx
const TabContext = createContext(null);

function Tabs({ children, defaultTab }) {
  const [active, setActive] = useState(defaultTab);
  return (
    <TabContext.Provider value={{ active, setActive }}>
      <div className="tabs">{children}</div>
    </TabContext.Provider>
  );
}

function Tab({ id, children }) {
  const { active, setActive } = useContext(TabContext);
  return (
    <button
      className={active === id ? 'active' : ''}
      onClick={() => setActive(id)}
    >
      {children}
    </button>
  );
}

function Panel({ id, children }) {
  const { active } = useContext(TabContext);
  return active === id ? <div>{children}</div> : null;
}

Tabs.Tab = Tab;
Tabs.Panel = Panel;

// Consumer API
<Tabs defaultTab="profile">
  <Tabs.Tab id="profile">Profile</Tabs.Tab>
  <Tabs.Tab id="settings">Settings</Tabs.Tab>
  <Tabs.Panel id="profile"><ProfileForm /></Tabs.Panel>
  <Tabs.Panel id="settings"><SettingsForm /></Tabs.Panel>
</Tabs>
```

---

### 14. What is the Render Props pattern?

**Answer:**
Render Props share logic by passing a **function as a prop** that returns JSX — the child delegates rendering control to the parent.

```jsx
function MouseTracker({ render }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}>
      {render(pos)}
    </div>
  );
}

// Usage
<MouseTracker render={({ x, y }) => <p>Mouse: {x}, {y}</p>} />
```

Custom Hooks generally provide a cleaner alternative:
```jsx
function useMouse() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const handler = e => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', handler);
    return () => window.removeEventListener('mousemove', handler);
  }, []);
  return pos;
}
```

---

### 15. What is the Higher-Order Component (HOC) pattern?

**Answer:**
A HOC is a function that takes a component and returns an enhanced component.

```jsx
function withAuth(WrappedComponent) {
  return function AuthGuard(props) {
    const { user } = useAuth();
    if (!user) return <Navigate to="/login" />;
    return <WrappedComponent {...props} user={user} />;
  };
}

const ProtectedDashboard = withAuth(Dashboard);
```

HOCs are mostly superseded by custom Hooks, but still appear in legacy codebases and library code (e.g., `connect()` in Redux).

---

## Routing

### 16. How does React Router v6 work?

**Answer:**

```jsx
import { BrowserRouter, Routes, Route, Link, useParams, useNavigate } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/users">Users</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/users" element={<UserList />} />
        <Route path="/users/:id" element={<UserDetail />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

function UserDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  return (
    <div>
      <p>User: {id}</p>
      <button onClick={() => navigate(-1)}>Back</button>
    </div>
  );
}
```

Key v6 changes vs v5: `<Switch>` → `<Routes>`, `component=` → `element=`, nested routes via `<Outlet />`.

---

### 17. How do you implement protected routes?

**Answer:**

```jsx
function PrivateRoute({ children }) {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) {
    // Redirect to login, remember the current path
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return children;
}

// Usage
<Routes>
  <Route path="/login" element={<Login />} />
  <Route
    path="/dashboard"
    element={
      <PrivateRoute>
        <Dashboard />
      </PrivateRoute>
    }
  />
</Routes>

// After login — redirect back
const location = useLocation();
const from = location.state?.from?.pathname || '/dashboard';
navigate(from, { replace: true });
```

---

## Testing

### 18. How do you test React components?

**Answer:**
Use **React Testing Library (RTL)** — test from the user's perspective, not implementation details.

```jsx
// Button.test.jsx
import { render, screen, fireEvent } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Button from './Button';

test('calls onClick when clicked', async () => {
  const handleClick = vi.fn();
  render(<Button onClick={handleClick}>Submit</Button>);

  const button = screen.getByRole('button', { name: /submit/i });
  await userEvent.click(button);

  expect(handleClick).toHaveBeenCalledTimes(1);
});
```

RTL query priority: `getByRole` > `getByLabelText` > `getByPlaceholderText` > `getByText` > `getByTestId`

---

### 19. How do you test async components?

**Answer:**

```jsx
test('loads and displays user profile', async () => {
  // Mock the API call
  vi.spyOn(api, 'getUser').mockResolvedValue({ name: 'Alice', email: 'alice@example.com' });

  render(<UserProfile userId="1" />);

  // Assert loading state
  expect(screen.getByText(/loading/i)).toBeInTheDocument();

  // Wait for data
  const name = await screen.findByText('Alice');
  expect(name).toBeInTheDocument();
  expect(screen.getByText('alice@example.com')).toBeInTheDocument();
});
```

Use `findBy*` (returns a promise) for async queries instead of `getBy*` (throws immediately if not found).

---

### 20. What is the difference between `getBy`, `queryBy`, and `findBy` in RTL?

**Answer:**

| Query | If not found | If found multiple | Use when |
|-------|-------------|-------------------|----------|
| `getBy*` | Throws error | Throws error | Element should always be present |
| `queryBy*` | Returns `null` | Throws error | Asserting element is absent |
| `findBy*` | Rejects promise | Rejects promise | Async — element appears after await |

```jsx
// Assert absence
expect(screen.queryByText('Error')).not.toBeInTheDocument();

// Wait for appearance
const el = await screen.findByRole('alert');
expect(el).toHaveTextContent('Success');
```

---

## React 18+ & Server Components

### 21. What are React Server Components (RSC)?

**Answer:**
Server Components render **on the server** and send only HTML to the client — no JavaScript bundle for those components. They can directly access databases, filesystems, and secrets.

```jsx
// app/users/page.jsx (Server Component — Next.js App Router)
// No 'use client' directive = Server Component by default
async function UsersPage() {
  // Direct DB access — no API needed
  const users = await db.user.findMany();

  return (
    <ul>
      {users.map(u => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

| | Server Components | Client Components |
|--|------------------|------------------|
| `useState`, `useEffect` | ❌ | ✅ |
| DB / file system access | ✅ | ❌ |
| JS sent to browser | ❌ (zero) | ✅ |
| Interactivity | ❌ | ✅ |

---

### 22. What is the `use` Hook (React 19)?

**Answer:**
`use` is a new Hook that can read the value of a Promise or Context inside render — and can be called conditionally (unlike other Hooks).

```jsx
// Reading a promise (suspends until resolved)
function UserCard({ userPromise }) {
  const user = use(userPromise); // suspends here until resolved
  return <p>{user.name}</p>;
}

// Reading context (conditional — unlike useContext)
function Theme({ invert }) {
  if (invert) {
    const theme = use(ThemeContext);
    return <div style={{ background: theme.inverted }}>...</div>;
  }
  return <div>...</div>;
}
```

Wrap with `<Suspense>` to handle the loading state when using `use` with promises.

---

## Code Traps

### 23. What is a stale closure in React?

**Answer:**
A stale closure occurs when a callback captures an outdated value from its enclosing scope.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const interval = setInterval(() => {
      // ❌ Stale — `count` is always 0 (captured at mount)
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(interval);
  }, []); // empty deps — effect never re-runs

  return <p>{count}</p>;
}
```

**Fix — use functional update:**
```jsx
setCount(prev => prev + 1); // always uses latest value
```

Or add `count` to the dependency array (effect re-runs and clears/restarts interval each time).

---

### 24. Why can't you call `setState` inside the render function directly?

**Answer:**
Calling `setState` during render creates an **infinite re-render loop**: render → setState → re-render → setState → ...

```jsx
function Bad() {
  const [count, setCount] = useState(0);
  setCount(count + 1); // ❌ Infinite loop — triggers re-render immediately
  return <p>{count}</p>;
}
```

Side effects and state updates during render belong in `useEffect` or event handlers.

---

### 25. What happens when you update an object in state incorrectly?

**Answer:**
React uses **reference equality** to detect state changes. Mutating an object without creating a new reference won't trigger a re-render.

```jsx
// ❌ Mutation — same reference, no re-render
const [user, setUser] = useState({ name: 'Alice', age: 30 });
user.age = 31;
setUser(user); // React sees same object — skips re-render

// ✅ Spread to new object — new reference, triggers re-render
setUser(prev => ({ ...prev, age: 31 }));

// ✅ Nested objects — spread each level
setUser(prev => ({
  ...prev,
  address: { ...prev.address, city: 'London' }
}));
```

Use **Immer** (`useImmer`) for deeply nested state to write mutating-style code that produces new references under the hood.

---
