# React Interview Questions — Frontend Scenarios

---

## Architecture & Design

### 1. How would you structure a large-scale React application?

**Answer:**
Use a **feature-based folder structure** rather than type-based:

```
src/
├── app/                  # App-level setup (router, providers, store)
│   ├── App.tsx
│   ├── router.tsx
│   └── store.ts
├── features/             # Domain features (self-contained)
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api.ts
│   │   └── store.ts
│   └── cart/
│       ├── components/
│       ├── hooks/
│       └── api.ts
├── shared/               # Truly cross-feature code
│   ├── components/       # Button, Modal, Input
│   ├── hooks/            # useDebounce, useLocalStorage
│   └── utils/
└── pages/                # Route-level compositions
```

Key principles:
- Features own their own state, components, and API calls
- `shared/` only contains things used by 3+ features
- No circular imports between features — use the app layer to compose them

---

### 2. How do you implement code splitting in React?

**Answer:**
Use `React.lazy` + `Suspense` at the route level for automatic code splitting:

```jsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings  = lazy(() => import('./pages/Settings'));
const Reports   = lazy(() => import('./pages/Reports'));

function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings"  element={<Settings />} />
        <Route path="/reports"   element={<Reports />} />
      </Routes>
    </Suspense>
  );
}
```

For component-level splitting (e.g., heavy modals loaded on demand):
```jsx
const HeavyChart = lazy(() => import('./HeavyChart'));

{showChart && (
  <Suspense fallback={<ChartSkeleton />}>
    <HeavyChart data={data} />
  </Suspense>
)}
```

---

### 3. How do you implement authentication in a React SPA?

**Answer:**

```jsx
// AuthProvider — manages auth state globally
function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Restore session on mount
    authService.getSession()
      .then(setUser)
      .catch(() => setUser(null))
      .finally(() => setLoading(false));
  }, []);

  const login = async (credentials) => {
    const user = await authService.login(credentials);
    setUser(user);
  };

  const logout = async () => {
    await authService.logout();
    setUser(null);
  };

  if (loading) return <FullPageSpinner />;

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// Token storage — HttpOnly cookie (server-set) is most secure.
// If using localStorage, always pair with short-lived access tokens + refresh tokens.
```

---

### 4. How do you handle API errors globally in React?

**Answer:**

**With React Query (recommended):**
```jsx
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 1,
      onError: (error) => toast.error(error.message),
    },
    mutations: {
      onError: (error) => toast.error(error.message),
    },
  },
});
```

**With Axios interceptors:**
```jsx
// api.ts
const api = axios.create({ baseURL: '/api' });

api.interceptors.response.use(
  res => res,
  error => {
    if (error.response?.status === 401) {
      authStore.logout();
      window.location.href = '/login';
    }
    if (error.response?.status === 403) {
      toast.error('You do not have permission.');
    }
    return Promise.reject(error);
  }
);
```

---

### 5. How do you implement infinite scrolling in React?

**Answer:**
Use `IntersectionObserver` to detect when a sentinel element enters the viewport:

```jsx
function InfiniteList() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteQuery({
    queryKey: ['posts'],
    queryFn: ({ pageParam = 1 }) => api.getPosts({ page: pageParam }),
    getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined,
  });

  const sentinelRef = useRef(null);

  useEffect(() => {
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting && hasNextPage && !isFetchingNextPage) {
        fetchNextPage();
      }
    });
    if (sentinelRef.current) observer.observe(sentinelRef.current);
    return () => observer.disconnect();
  }, [hasNextPage, isFetchingNextPage, fetchNextPage]);

  const posts = data?.pages.flatMap(p => p.items) ?? [];

  return (
    <>
      {posts.map(post => <PostCard key={post.id} post={post} />)}
      <div ref={sentinelRef} />
      {isFetchingNextPage && <Spinner />}
    </>
  );
}
```

---

### 6. How do you implement optimistic updates?

**Answer:**
Update the UI immediately before the server confirms, then roll back on failure:

```jsx
const queryClient = useQueryClient();

const likeMutation = useMutation({
  mutationFn: (postId) => api.likePost(postId),

  onMutate: async (postId) => {
    await queryClient.cancelQueries(['post', postId]);
    const previous = queryClient.getQueryData(['post', postId]);

    // Optimistically update
    queryClient.setQueryData(['post', postId], old => ({
      ...old,
      likes: old.likes + 1,
      liked: true,
    }));

    return { previous }; // snapshot for rollback
  },

  onError: (err, postId, context) => {
    // Roll back on failure
    queryClient.setQueryData(['post', postId], context.previous);
    toast.error('Failed to like post');
  },

  onSettled: (_, __, postId) => {
    queryClient.invalidateQueries(['post', postId]);
  },
});
```

---

### 7. How do you implement a debounced search input?

**Answer:**

```jsx
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debounced;
}

function SearchBar() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 400);

  const { data, isLoading } = useQuery({
    queryKey: ['search', debouncedQuery],
    queryFn: () => api.search(debouncedQuery),
    enabled: debouncedQuery.length > 2,
  });

  return (
    <div>
      <input
        value={query}
        onChange={e => setQuery(e.target.value)}
        placeholder="Search..."
      />
      {isLoading && <Spinner />}
      <ResultsList items={data} />
    </div>
  );
}
```

---

## Forms

### 8. How do you manage complex forms in React?

**Answer:**
Use **React Hook Form** — it avoids re-rendering the form on every keystroke (uncontrolled by default) and provides validation integration with Zod/Yup.

```jsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Invalid email'),
  age: z.number().min(18, 'Must be 18+'),
});

function RegistrationForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm({
    resolver: zodResolver(schema),
  });

  const onSubmit = async (data) => {
    await api.register(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} />
      {errors.name && <p>{errors.name.message}</p>}

      <input {...register('email')} />
      {errors.email && <p>{errors.email.message}</p>}

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Registering...' : 'Register'}
      </button>
    </form>
  );
}
```

---

### 9. How do you handle multi-step forms?

**Answer:**

```jsx
const STEPS = ['Account', 'Profile', 'Review'];

function MultiStepForm() {
  const [step, setStep] = useState(0);
  const [formData, setFormData] = useState({});

  const next = (data) => {
    setFormData(prev => ({ ...prev, ...data }));
    setStep(s => s + 1);
  };

  const submit = async (data) => {
    const final = { ...formData, ...data };
    await api.createUser(final);
  };

  return (
    <div>
      <StepIndicator current={step} steps={STEPS} />
      {step === 0 && <AccountStep onNext={next} />}
      {step === 1 && <ProfileStep onNext={next} onBack={() => setStep(0)} />}
      {step === 2 && <ReviewStep data={formData} onSubmit={submit} />}
    </div>
  );
}
```

---

## Performance Scenarios

### 10. How do you fix a slow list rendering 10,000 items?

**Answer:**
Use **virtual scrolling** (windowing) — only render the items currently visible in the viewport.

```jsx
import { FixedSizeList } from 'react-window';

const Row = ({ index, style, data }) => (
  <div style={style}>
    {data[index].name}
  </div>
);

function HugeList({ items }) {
  return (
    <FixedSizeList
      height={600}
      width="100%"
      itemCount={items.length}
      itemSize={50}       // row height in px
      itemData={items}
    >
      {Row}
    </FixedSizeList>
  );
}
```

Libraries: `react-window` (lightweight), `react-virtual` (TanStack), `react-virtuoso` (variable row heights).

---

### 11. How do you profile and debug React performance?

**Answer:**

**React DevTools Profiler:**
1. Open DevTools → Profiler tab
2. Record a session
3. Identify components with high render time or frequent re-renders

**`why-did-you-render` library:**
```jsx
import whyDidYouRender from '@welldone-software/why-did-you-render';
whyDidYouRender(React, { trackAllPureComponents: true });

// Now React logs unnecessary re-renders to the console
MyComponent.whyDidYouRender = true;
```

**Chrome Performance tab:**
- Look for long tasks (>50ms) in the main thread
- Identify layout thrashing or excessive paint calls

---

### 12. How do you prevent layout thrashing in React?

**Answer:**
Layout thrashing occurs when JavaScript reads layout properties (causing the browser to recalculate layout) immediately after writing to the DOM.

```jsx
// ❌ Forces synchronous layout recalculation on every frame
function bad() {
  elements.forEach(el => {
    const h = el.offsetHeight;   // read — forces layout
    el.style.height = h + 'px';  // write
  });
}

// ✅ Batch reads before writes
function good() {
  const heights = elements.map(el => el.offsetHeight); // all reads
  elements.forEach((el, i) => { el.style.height = heights[i] + 'px'; }); // all writes
}
```

In React: batch DOM reads in `useLayoutEffect`, avoid reading `offsetHeight`/`getBoundingClientRect` inside render.

---

## Accessibility (a11y)

### 13. How do you build accessible React components?

**Answer:**

```jsx
// ✅ Semantic HTML — prefer over divs
<button onClick={handleDelete} aria-label={`Delete ${item.name}`}>
  <TrashIcon aria-hidden="true" />
</button>

// ✅ Announce dynamic changes to screen readers
function Notification({ message }) {
  return (
    <div role="status" aria-live="polite">
      {message}
    </div>
  );
}

// ✅ Trap focus inside modal
function Modal({ isOpen, onClose, children }) {
  const modalRef = useRef(null);

  useEffect(() => {
    if (isOpen) modalRef.current?.focus();
  }, [isOpen]);

  return isOpen ? (
    <div role="dialog" aria-modal="true" ref={modalRef} tabIndex={-1}>
      {children}
      <button onClick={onClose}>Close</button>
    </div>
  ) : null;
}
```

Key checklist: semantic HTML, ARIA labels, keyboard navigation, focus management, color contrast, `aria-live` for dynamic updates.

---

## Security

### 14. How do you prevent XSS in React?

**Answer:**
React auto-escapes all JSX expressions — values in `{}` are never treated as raw HTML.

```jsx
// ✅ Safe — React escapes this
const userInput = '<script>alert("xss")</script>';
<p>{userInput}</p>  // renders as literal text, not HTML

// ❌ Dangerous — bypass escaping
<div dangerouslySetInnerHTML={{ __html: userInput }} />
```

When you must use `dangerouslySetInnerHTML`:
```jsx
import DOMPurify from 'dompurify';

<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(richText) }} />
```

Other practices:
- Never pass user input to `eval()`, `new Function()`, or `setTimeout(string)`
- Set `Content-Security-Policy` headers on the server
- Use HttpOnly cookies for tokens — not localStorage

---

### 15. How do you secure API calls in a React app?

**Answer:**

```
1. Tokens — store in memory (React state) or HttpOnly cookies
   - Memory: lost on refresh but XSS-safe
   - HttpOnly cookie: XSS-safe; needs CSRF protection

2. Refresh token rotation — short-lived access tokens (15 min),
   long-lived refresh tokens in HttpOnly cookie

3. Axios interceptor — attach token to every request:
```

```jsx
api.interceptors.request.use(config => {
  const token = tokenStore.get(); // from memory, not localStorage
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

api.interceptors.response.use(
  res => res,
  async error => {
    if (error.response?.status === 401 && !error.config._retry) {
      error.config._retry = true;
      const newToken = await authService.refreshToken();
      tokenStore.set(newToken);
      error.config.headers.Authorization = `Bearer ${newToken}`;
      return api(error.config);
    }
    return Promise.reject(error);
  }
);
```

---

## Real-World Scenarios

### 16. How do you implement a real-time notification system?

**Answer:**

```jsx
function useNotifications(userId) {
  const [notifications, setNotifications] = useState([]);
  const queryClient = useQueryClient();

  useEffect(() => {
    const eventSource = new EventSource(`/api/notifications/stream/${userId}`);

    eventSource.onmessage = (event) => {
      const notification = JSON.parse(event.data);
      setNotifications(prev => [notification, ...prev]);

      // Invalidate related queries
      if (notification.type === 'ORDER_UPDATE') {
        queryClient.invalidateQueries(['orders']);
      }

      // Show toast
      toast(notification.message);
    };

    eventSource.onerror = () => eventSource.close();

    return () => eventSource.close();
  }, [userId, queryClient]);

  return notifications;
}
```

Alternatives: WebSocket (`socket.io-client`), polling (simple but inefficient), SSE (Server-Sent Events, shown above — one-way, simpler than WebSocket).

---

### 17. How do you implement drag-and-drop in React?

**Answer:**

**Using `@dnd-kit` (modern, accessible):**
```jsx
import { DndContext, closestCenter } from '@dnd-kit/core';
import { SortableContext, useSortable, arrayMove } from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';

function SortableItem({ id, label }) {
  const { attributes, listeners, setNodeRef, transform, transition } = useSortable({ id });
  const style = { transform: CSS.Transform.toString(transform), transition };

  return (
    <div ref={setNodeRef} style={style} {...attributes} {...listeners}>
      {label}
    </div>
  );
}

function SortableList({ items, setItems }) {
  function handleDragEnd(event) {
    const { active, over } = event;
    if (active.id !== over?.id) {
      setItems(prev => {
        const oldIdx = prev.findIndex(i => i.id === active.id);
        const newIdx = prev.findIndex(i => i.id === over.id);
        return arrayMove(prev, oldIdx, newIdx);
      });
    }
  }

  return (
    <DndContext collisionDetection={closestCenter} onDragEnd={handleDragEnd}>
      <SortableContext items={items.map(i => i.id)}>
        {items.map(i => <SortableItem key={i.id} id={i.id} label={i.label} />)}
      </SortableContext>
    </DndContext>
  );
}
```

---

### 18. How would you implement a theme switcher (dark/light mode)?

**Answer:**

```jsx
// useTheme.js
function useTheme() {
  const [theme, setTheme] = useState(() => {
    return localStorage.getItem('theme')
      || (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
  });

  useEffect(() => {
    document.documentElement.setAttribute('data-theme', theme);
    localStorage.setItem('theme', theme);
  }, [theme]);

  const toggle = () => setTheme(t => t === 'dark' ? 'light' : 'dark');

  return { theme, toggle };
}

// CSS
:root[data-theme="light"] {
  --bg: #ffffff;
  --text: #111111;
}
:root[data-theme="dark"] {
  --bg: #1a1a2e;
  --text: #e0e0e0;
}

body {
  background: var(--bg);
  color: var(--text);
}
```

---

### 19. How do you implement pagination in React?

**Answer:**

```jsx
function usePagination({ totalItems, itemsPerPage = 10 }) {
  const [page, setPage] = useState(1);
  const totalPages = Math.ceil(totalItems / itemsPerPage);

  return {
    page,
    totalPages,
    goTo: (p) => setPage(Math.max(1, Math.min(p, totalPages))),
    next: () => setPage(p => Math.min(p + 1, totalPages)),
    prev: () => setPage(p => Math.max(p - 1, 1)),
    offset: (page - 1) * itemsPerPage,
  };
}

function UserTable() {
  const { data } = useQuery(['users-count'], api.getUserCount);
  const { page, totalPages, goTo, next, prev, offset } = usePagination({
    totalItems: data?.count ?? 0,
  });

  const { data: users } = useQuery(
    ['users', page],
    () => api.getUsers({ offset, limit: 10 }),
    { keepPreviousData: true } // prevents flicker between pages
  );

  return (
    <>
      <Table rows={users} />
      <PaginationBar page={page} total={totalPages} onGoTo={goTo} onNext={next} onPrev={prev} />
    </>
  );
}
```

---

### 20. How do you handle WebSocket connections in React?

**Answer:**

```jsx
function useWebSocket(url) {
  const [messages, setMessages] = useState([]);
  const [status, setStatus] = useState('connecting');
  const wsRef = useRef(null);

  useEffect(() => {
    const ws = new WebSocket(url);
    wsRef.current = ws;

    ws.onopen    = () => setStatus('connected');
    ws.onclose   = () => setStatus('disconnected');
    ws.onerror   = () => setStatus('error');
    ws.onmessage = (e) => {
      setMessages(prev => [...prev, JSON.parse(e.data)]);
    };

    return () => ws.close();
  }, [url]);

  const send = useCallback((data) => {
    if (wsRef.current?.readyState === WebSocket.OPEN) {
      wsRef.current.send(JSON.stringify(data));
    }
  }, []);

  return { messages, status, send };
}

function ChatRoom({ roomId }) {
  const { messages, status, send } = useWebSocket(`wss://api.example.com/chat/${roomId}`);
  const [input, setInput] = useState('');

  return (
    <div>
      <p>Status: {status}</p>
      <ul>{messages.map((m, i) => <li key={i}>{m.text}</li>)}</ul>
      <input value={input} onChange={e => setInput(e.target.value)} />
      <button onClick={() => { send({ text: input }); setInput(''); }}>Send</button>
    </div>
  );
}
```

---
