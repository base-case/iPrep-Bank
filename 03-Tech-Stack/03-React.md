# React — Interview Prep

> Tailored for Om Patel. You build pharma frontends in React, use Next.js at Liquify Solutions, and built **retroUI** (a reusable React component library) and **postER** (AI social content creator with a React frontend). Most "React component design" questions map directly onto retroUI — lean on it.

---

## 1. What is React & Why? ⭐

**React is a JavaScript library for building user interfaces** out of reusable, composable components. It is **declarative** and **component-based**.

### Declarative vs Imperative — explain the WHY

**Imperative** (vanilla JS / jQuery): you tell the browser *how* to update the DOM, step by step.

```js
// Imperative — you manage every step
const li = document.createElement('li');
li.textContent = todo.text;
li.classList.add('done');
ul.appendChild(li);
// ...and you must manually remove/update later
```

**Declarative** (React): you describe *what* the UI should look like for a given state, and React figures out *how* to get there.

```jsx
// Declarative — describe the result, React does the DOM work
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(t => (
        <li key={t.id} className={t.done ? 'done' : ''}>{t.text}</li>
      ))}
    </ul>
  );
}
```

**Why this matters:** as state grows, imperative DOM manipulation becomes a tangle of "what changed, and what must I touch?" React lets you think in terms of `UI = f(state)`. You change state; React re-renders. Far fewer bugs.

### Component-based

UIs are trees of components. A `Button` doesn't care who uses it. retroUI is exactly this idea taken to its logical end — a library of pure, reusable building blocks (`Button`, `Card`, `Input`) that any app can compose.

**Core mental model:**

```
        state / props
             │
             ▼
   ┌──────────────────┐
   │   Component(f)    │   UI = f(state, props)
   └──────────────────┘
             │
             ▼
        React element tree
             │
             ▼
   Virtual DOM → diff → real DOM update
```

---

## 2. JSX

JSX is syntactic sugar over `React.createElement`. It *looks* like HTML but it's JavaScript.

```jsx
const el = <h1 className="title">Hello {name}</h1>;
// compiles (roughly) to:
const el = React.createElement('h1', { className: 'title' }, 'Hello ', name);
```

**Key JSX rules to know for interviews:**

- `className` not `class`; `htmlFor` not `for` (because `class`/`for` are reserved words in JS).
- One root element per return (or a Fragment `<>...</>`).
- `{}` embeds any JS expression — not statements. `{cond ? a : b}` works; `{if(...)}` does not.
- Attributes are camelCase: `onClick`, `tabIndex`, `onChange`.
- Self-close tags: `<img />`, `<Input />`.

```jsx
// Fragment avoids an extra wrapper <div>
return (
  <>
    <Header />
    <Main />
  </>
);
```

**🎤 Q: Why must JSX return a single root?** Because a component function returns *one* element (one `createElement` call at the top). Fragments give you grouping without an extra DOM node.

---

## 3. Virtual DOM & Reconciliation / Diffing ⭐ (high-frequency)

### The problem

Touching the real DOM is expensive (layout, reflow, repaint). If you re-rendered the whole real DOM on every state change, apps would crawl.

### The solution: Virtual DOM

The **Virtual DOM (VDOM)** is a lightweight JS object representation of the UI. On every render, React builds a *new* VDOM tree, **diffs** it against the previous one, computes the **minimal set of changes**, and applies only those to the real DOM. This process is called **reconciliation**.

```
 STATE CHANGES
      │
      ▼
┌─────────────┐      ┌─────────────┐
│  Old VDOM   │      │  New VDOM   │   (new tree from render())
│             │      │             │
│    <ul>     │      │    <ul>     │
│   /    \    │ diff │   /   |  \  │
│ <li>  <li>  │ ───► │ <li> <li> <li>
│  A     B    │      │  A    B    C │
└─────────────┘      └─────────────┘
      │
      ▼
  DIFF RESULT: "append one <li>C"
      │
      ▼
  Patch REAL DOM (only the new node)
```

### Diffing heuristics (the rules React actually uses)

React's diff is **O(n)**, not O(n³), because of two assumptions:

1. **Different element types → throw away the subtree and rebuild.** `<div>` becoming `<span>` means React unmounts the old tree and mounts a new one.
2. **Lists use `key`** to match elements across renders.

### Keys — and WHY they matter ⭐

```jsx
{items.map(item => <Row key={item.id} data={item} />)}
```

**Why keys?** Without a stable key, React matches list children **by index**. If you insert at the top or reorder, every index shifts → React thinks every item changed → wasted re-renders **and state bugs** (e.g., an input's value sticking to the wrong row).

```
WITHOUT stable keys (index keys), insert "X" at front:

old: [A(0), B(1), C(2)]
new: [X(0), A(1), B(2), C(3)]
React compares by index: pos0 A→X (mutate), pos1 B→A (mutate), ... → almost everything re-rendered

WITH id keys:
React sees X is new → inserts one node, A/B/C untouched
```

**Rules for keys:**
- Use a **stable, unique** id (DB id, uuid). 
- **Don't use array index** as key if the list can reorder/insert/delete.
- Keys only need to be unique **among siblings**, not globally.

**🎤 Q: Is the Virtual DOM faster than the real DOM?** Not inherently — it's an *extra* layer. It's faster *in practice* because it batches and minimizes real DOM writes, which are the expensive part. The real win is the *programming model* (declarative).

> **Note (modern React):** React 16+ uses the **Fiber** architecture, which makes reconciliation interruptible/prioritizable (concurrent rendering). The VDOM mental model above still holds.

---

## 4. Function vs Class Components

```jsx
// Function component (modern, preferred)
function Greeting({ name }) {
  const [count, setCount] = useState(0);
  return <h1>Hi {name}, clicked {count}</h1>;
}

// Class component (legacy, still seen in old codebases)
class Greeting extends React.Component {
  state = { count: 0 };
  render() { return <h1>Hi {this.props.name}, clicked {this.state.count}</h1>; }
}
```

| | Function | Class |
|---|---|---|
| State | `useState`/`useReducer` | `this.state` / `setState` |
| Side effects | `useEffect` | lifecycle methods |
| `this` keyword | none (no binding pain) | yes (binding gotchas) |
| Reusable logic | **custom hooks** | HOCs / render props |
| Verbosity | low | higher |

**Why function components won:** hooks let you reuse stateful logic without wrapper hell (HOCs/render props), and there's no confusing `this` binding. retroUI and postER are 100% function components.

---

## 5. Props vs State ⭐

| | Props | State |
|---|---|---|
| Owner | parent (passed in) | the component itself |
| Mutable? | **read-only** inside the component | mutable via setter |
| Triggers re-render? | yes (when parent re-renders) | yes (on `setState`) |
| Purpose | configure / pass data down | track changing data over time |

```jsx
// Button in retroUI: variant/size are PROPS (configuration)
function Button({ variant = 'primary', size = 'md', children }) {
  return <button className={`btn ${variant} ${size}`}>{children}</button>;
}

// A counter: count is STATE (owned, changes over time)
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

**Golden rule:** **never mutate props or state directly.** Always use the setter and treat both as immutable.

```jsx
// ❌ WRONG — mutating state
todos.push(newTodo); setTodos(todos);     // same reference → React may skip re-render
// ✅ RIGHT — new array
setTodos([...todos, newTodo]);
```

**🎤 Q: Why is direct mutation bad?** React decides whether to re-render by comparing references (`Object.is`). If you mutate in place, the reference is unchanged → no re-render, or subtle stale-UI bugs.

---

## 6. Hooks Deep-Dive ⭐⭐ (the most-asked React topic)

Hooks let function components use state and lifecycle features.

### Rules of Hooks (memorize)

1. **Only call hooks at the top level** — never inside loops, conditions, or nested functions.
2. **Only call hooks from React functions** — components or custom hooks.

**Why?** React tracks hooks by **call order**, not by name. If a hook is conditionally skipped, the order shifts and React associates state with the wrong hook.

```jsx
// ❌ breaks the order rule
if (loggedIn) { const [x] = useState(0); }
// ✅
const [x] = useState(0);
if (loggedIn) { /* use x */ }
```

### 6.1 `useState`

```jsx
const [value, setValue] = useState(initial);
```

- `setValue(next)` replaces the value and schedules a re-render.
- **Functional update** when next depends on previous: `setCount(c => c + 1)`. Critical inside async or batched updates.
- Lazy init for expensive initial values: `useState(() => expensiveCompute())` — runs once.

```jsx
// ❌ stale value in a loop / async
setCount(count + 1); setCount(count + 1);  // both use same count → +1
// ✅
setCount(c => c + 1); setCount(c => c + 1); // → +2
```

### 6.2 `useEffect` — the big one

`useEffect` runs **side effects** (data fetching, subscriptions, timers, manual DOM, logging) *after* render.

```jsx
useEffect(() => {
  // effect body — runs after render
  return () => { /* cleanup — runs before next effect & on unmount */ };
}, [dep1, dep2]); // dependency array
```

#### Dependency array — the three modes

```jsx
useEffect(() => {...});          // runs after EVERY render
useEffect(() => {...}, []);      // runs ONCE on mount
useEffect(() => {...}, [a, b]);  // runs on mount + whenever a or b changes
```

#### useEffect ↔ lifecycle mapping

```
Class lifecycle              Function (useEffect)
──────────────────────────────────────────────────
componentDidMount       →   useEffect(() => {...}, [])
componentDidUpdate      →   useEffect(() => {...}, [deps])
componentWillUnmount    →   useEffect(() => { return () => {...} }, [])
```

```
 MOUNT          RE-RENDER (dep changed)        UNMOUNT
   │                    │                          │
 render               render                       │
   │                    │                          │
 [DOM]                cleanup(prev)              cleanup
   │                    │                          
 effect()             effect()                     
```

#### Cleanup — WHY it exists

Cleanup prevents leaks and stale work. It runs **before the next effect** and **on unmount**.

```jsx
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);   // ← without this, intervals stack up
}, []);

useEffect(() => {
  const sub = socket.subscribe(onMsg);
  return () => sub.unsubscribe();   // avoid "setState on unmounted component"
}, []);
```

#### Common bug: the infinite loop ⭐

```jsx
// ❌ INFINITE LOOP: effect sets state that's in (or implied by) deps
useEffect(() => {
  setData(fetchedData);   // setData re-renders → effect runs again → ...
}); // ← no dep array!

// ❌ object/array dep recreated every render
useEffect(() => {...}, [{ id }]); // new object each render → always "changed"

// ✅ fix: depend on primitives, give a real dep array
useEffect(() => {...}, [id]);
```

**Why it loops:** no dep array → effect runs every render; the effect causes a render → repeat forever. Always ask: "what *primitive* values does this effect truly depend on?"

#### Data fetching with useEffect (cancellation pattern)

```jsx
useEffect(() => {
  let cancelled = false;
  const controller = new AbortController();

  (async () => {
    try {
      const res = await fetch(`/api/posts/${id}`, { signal: controller.signal });
      const json = await res.json();
      if (!cancelled) setPosts(json);
    } catch (e) {
      if (e.name !== 'AbortError') setError(e);
    }
  })();

  return () => { cancelled = true; controller.abort(); };
}, [id]);
```

> In **postER**, fetching generated AI captions or scheduled posts uses exactly this pattern — guard against setting state after the component unmounts or the `id` changes mid-flight.

> In a real app you'd often use **React Query / SWR** for caching, retries, and dedup instead of raw `useEffect`.

### 6.3 `useContext`

Reads a context value without prop drilling.

```jsx
const ThemeContext = createContext('light');

function App() {
  return <ThemeContext.Provider value="dark"><Toolbar /></ThemeContext.Provider>;
}
function Button() {
  const theme = useContext(ThemeContext); // no props passed down the tree
  return <button className={theme}>…</button>;
}
```

> retroUI could expose a `<ThemeProvider>` so every component reads theme tokens from context instead of accepting a `theme` prop everywhere.

### 6.4 `useRef`

A mutable container whose `.current` **persists across renders** and **does NOT trigger re-render** when changed.

```jsx
// 1) Accessing DOM nodes
const inputRef = useRef(null);
<input ref={inputRef} />;
inputRef.current.focus();

// 2) Holding mutable values without re-rendering
const renderCount = useRef(0);
renderCount.current++;            // changing this won't re-render

// 3) Storing a timer/previous value
const prev = useRef();
useEffect(() => { prev.current = value; });
```

**state vs ref:** changing state re-renders; changing a ref does not. Use refs for things the UI doesn't need to react to (timer ids, DOM nodes, "did I already fetch?" flags).

### 6.5 `useMemo`

Memoizes an **expensive computed value**; recomputes only when deps change.

```jsx
const sorted = useMemo(() => bigList.sort(compare), [bigList]);
```

### 6.6 `useCallback`

Memoizes a **function reference** so it's stable across renders.

```jsx
const handleClick = useCallback(() => doThing(id), [id]);
```

**When & why:** stable function/value references matter when (a) passing callbacks to **`React.memo`-wrapped children** (so they don't re-render), or (b) using them as **effect dependencies**. `useCallback(fn, deps)` ≈ `useMemo(() => fn, deps)`.

```
useMemo    → memoize a VALUE  (result of a computation)
useCallback→ memoize a FUNCTION (the function itself)
```

**Anti-pattern:** wrapping *everything* in useMemo/useCallback. They have their own cost (memory + dep comparison). Use them when there's a measured re-render or a genuinely expensive computation.

### 6.7 Custom Hooks

Extract reusable stateful logic into a `useXxx` function.

```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  useEffect(() => {
    let alive = true;
    fetch(url).then(r => r.json()).then(d => alive && (setData(d), setLoading(false)));
    return () => { alive = false; };
  }, [url]);
  return { data, loading };
}

// usage
const { data, loading } = useFetch('/api/posts');
```

> retroUI could ship hooks like `useDisclosure()` (open/close state for modals), `useMediaQuery()`, `useLocalStorage()` — reusable logic alongside the components.

---

## 7. Component Lifecycle

```
 ┌────────────── MOUNTING ──────────────┐
 │  constructor / useState init          │
 │  render                               │
 │  DOM committed                        │
 │  useEffect(()=>{}, [])  / didMount    │
 └───────────────────────────────────────┘
                │  state/props change
                ▼
 ┌───────────── UPDATING ───────────────┐
 │  render                               │
 │  DOM updated                          │
 │  cleanup(prev) → useEffect(deps)      │
 └───────────────────────────────────────┘
                │  removed from tree
                ▼
 ┌──────────── UNMOUNTING ──────────────┐
 │  cleanup() / willUnmount              │
 └───────────────────────────────────────┘
```

---

## 8. Controlled vs Uncontrolled Components

**Controlled:** React state is the single source of truth for the input.

```jsx
const [name, setName] = useState('');
<input value={name} onChange={e => setName(e.target.value)} />;
```

**Uncontrolled:** the DOM holds the value; you read it via a ref.

```jsx
const ref = useRef();
<input defaultValue="hi" ref={ref} />;  // read ref.current.value on submit
```

| | Controlled | Uncontrolled |
|---|---|---|
| Source of truth | React state | DOM |
| Validation on type | easy | harder |
| Re-render per keystroke | yes | no |
| Use when | most forms | simple/perf-sensitive, file inputs |

> A retroUI `<Input>` should ideally support **both**: accept `value`+`onChange` (controlled) but fall back to `defaultValue` (uncontrolled) — like the native input does.

---

## 9. Lifting State Up & Prop Drilling

### Lifting state up

When two siblings need the same state, move it to their **closest common ancestor** and pass it down.

```jsx
function Parent() {
  const [query, setQuery] = useState('');
  return (<><SearchBar query={query} onChange={setQuery} /><Results query={query} /></>);
}
```

### Prop drilling — and fixes

Passing props through many intermediate components that don't use them.

```
<App> ── theme ──► <Page> ── theme ──► <Sidebar> ── theme ──► <Button uses theme>
         (Page and Sidebar don't care about theme — drilling)
```

**Fixes:**
1. **Context API** — for low-frequency global-ish data (theme, auth, locale).
2. **Composition** — pass JSX as `children`/props so the middle layer doesn't need the data.
3. **State management library** (Redux/Zustand) for large, frequently-updated global state.

---

## 10. Conditional Rendering & Lists

```jsx
{isLoading && <Spinner />}                 // render or nothing
{user ? <Profile /> : <Login />}           // either/or
{items.length === 0 ? <Empty /> : <List items={items} />}

{posts.map(p => <PostCard key={p.id} post={p} />)}  // lists need keys
```

**Gotcha:** `{count && <Badge/>}` renders a literal `0` when `count===0` (because `0` is falsy but still a valid React child). Use `{count > 0 && <Badge/>}` or `{!!count && ...}`.

---

## 11. State Management — Context vs Redux ⭐

### Context API

Built-in. Great for **low-frequency** global data: theme, current user, language.

**Caveat:** every consumer re-renders when the context value changes. Don't put rapidly-changing or huge state in one context — split contexts or memoize the value.

```jsx
<AuthContext.Provider value={useMemo(() => ({ user, login }), [user])}>
```

### Redux

A predictable, centralized store with a strict one-way data flow. Use **Redux Toolkit (RTK)** today — far less boilerplate.

```
 ┌──────────┐   dispatch(action)   ┌──────────┐
 │   View   │ ───────────────────► │ Reducer  │
 │(component)│                     │(pure fn) │
 └──────────┘                      └──────────┘
      ▲                                  │
      │     subscribe / useSelector      │ returns new state
      │                                  ▼
 ┌──────────┐  ◄───────────────────  ┌──────────┐
 │  Store   │       new state        │  Store   │
 └──────────┘                        └──────────┘

 Action → Reducer (pure) → new Store state → View re-renders
```

```js
// Redux Toolkit slice
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] },
  reducers: {
    addItem: (state, action) => { state.items.push(action.payload); } // Immer → immutable under the hood
  }
});
```

### When to choose which

| Use Context | Use Redux (or Zustand) |
|---|---|
| Theme, auth, locale | Large, complex app state |
| Low update frequency | Frequent updates, many slices |
| Few consumers | Many components, cross-cutting |
| No need for devtools/middleware | Time-travel debugging, middleware (thunks/sagas) |

**For postER:** auth/user and theme → Context is plenty. If post-scheduling/queue state grew complex with optimistic updates, Redux Toolkit or Zustand would be justified.

---

## 12. Performance Optimization ⭐

### Why components re-render

A component re-renders when: its **state changes**, its **props change**, its **parent re-renders**, or its **context value changes**.

### Tools

**1. `React.memo`** — skip re-render if props are shallow-equal.

```jsx
const Row = React.memo(function Row({ data }) { return <li>{data.text}</li>; });
```

**2. `useMemo` / `useCallback`** — keep referenced values/functions stable so `React.memo` actually works (a new inline function prop defeats `memo`).

```jsx
const onSelect = useCallback(id => setSelected(id), []);
<Row data={d} onSelect={onSelect} />;  // stable onSelect → Row stays memoized
```

**3. Code splitting & lazy loading**

```jsx
const Dashboard = React.lazy(() => import('./Dashboard'));
<Suspense fallback={<Spinner/>}><Dashboard /></Suspense>;
```

Splits a big bundle so users download only what they need → faster initial load. In postER, the heavy AI-generation / editor screen is a great lazy-load candidate.

**4. Other wins:** virtualize long lists (`react-window`), avoid creating new objects/arrays in render passed as props, lift expensive state down, debounce inputs, use keys correctly.

**Anti-pattern:** premature memoization. Profile first (React DevTools Profiler), then optimize the actual hot path.

---

## 13. React Router (basics)

```jsx
import { BrowserRouter, Routes, Route, Link, useParams, useNavigate } from 'react-router-dom';

<BrowserRouter>
  <nav><Link to="/">Home</Link><Link to="/posts">Posts</Link></nav>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/posts/:id" element={<Post />} />
    <Route path="*" element={<NotFound />} />
  </Routes>
</BrowserRouter>;

function Post() {
  const { id } = useParams();          // read URL param
  const navigate = useNavigate();      // programmatic nav
  return <button onClick={() => navigate('/')}>Back</button>;
}
```

> Note: in **Next.js** you use file-based routing (`app/` or `pages/`) instead of React Router.

---

## 14. Building a Reusable Component Library (retroUI) ⭐

This is *your* signature project — interviewers love asking about component API design.

### Principle 1 — Composition over configuration

Don't make one giant component with 30 props. Compose smaller pieces.

```jsx
// ❌ config explosion
<Card title="x" subtitle="y" footerButtons={[...]} headerIcon={...} />

// ✅ composition via children
<Card>
  <Card.Header>Title</Card.Header>
  <Card.Body>…</Card.Body>
  <Card.Footer><Button>Save</Button></Card.Footer>
</Card>
```

### Principle 2 — `children` & a clean props API

```jsx
function Button({ variant = 'primary', size = 'md', as: Tag = 'button', className = '', ...rest }) {
  return <Tag className={cn('btn', variant, size, className)} {...rest} />;
}
```

Notes that score points:
- **Spread `...rest`** so consumers can pass `onClick`, `aria-*`, `type`, etc. — don't whitelist every native prop.
- **Accept & merge `className`** so users can override styles.
- **`as` / polymorphic prop** lets `<Button as="a" href="…">` render an anchor.
- **Sensible defaults** for every prop.
- **`forwardRef`** so users can grab the DOM node.

```jsx
const Input = React.forwardRef(({ className, ...rest }, ref) => (
  <input ref={ref} className={cn('input', className)} {...rest} />
));
```

### Principle 3 — Compound components

Share implicit state between related parts via context.

```jsx
const TabsCtx = createContext();
function Tabs({ children, defaultValue }) {
  const [active, setActive] = useState(defaultValue);
  return <TabsCtx.Provider value={{ active, setActive }}>{children}</TabsCtx.Provider>;
}
Tabs.List = ({ children }) => <div role="tablist">{children}</div>;
Tabs.Tab  = ({ value, children }) => {
  const { active, setActive } = useContext(TabsCtx);
  return <button aria-selected={active===value} onClick={() => setActive(value)}>{children}</button>;
};
Tabs.Panel = ({ value, children }) => {
  const { active } = useContext(TabsCtx);
  return active === value ? <div role="tabpanel">{children}</div> : null;
};

// usage
<Tabs defaultValue="a">
  <Tabs.List><Tabs.Tab value="a">A</Tabs.Tab><Tabs.Tab value="b">B</Tabs.Tab></Tabs.List>
  <Tabs.Panel value="a">First</Tabs.Panel>
  <Tabs.Panel value="b">Second</Tabs.Panel>
</Tabs>;
```

### Other library concerns to mention

- **Theming via Tailwind** + a `cn()`/`clsx` utility to merge classes (`tailwind-merge` to dedupe conflicts).
- **Accessibility**: roles, `aria-*`, keyboard handling — a library must be a11y-correct.
- **Controlled + uncontrolled** support (see §8).
- **TypeScript prop types** for autocomplete and safety.
- **Tree-shakeable exports** so apps only bundle what they import.
- **Docs / Storybook** for each component.

**🎤 Q: How do you design a flexible component API?** Defaults + `...rest` spread + `className` merge + composition (children/compound) + `forwardRef` + controlled/uncontrolled support. Keep the "happy path" simple, allow escape hatches.

---

## 15. React vs Next.js & Rendering Strategies (you use Next.js)

React is a library; you bring your own routing, data fetching, build setup. **Next.js** is a framework on top of React that adds file-based routing, SSR/SSG, API routes, image optimization, and bundling out of the box.

### CSR vs SSR vs SSG vs ISR

```
CSR (plain React / Vite):
  Browser gets near-empty HTML → downloads JS → React renders in browser
  + simple, app-like   − slow first paint, weak SEO

SSR (Next.js, per request):
  Server renders HTML for THIS request → sends full HTML → hydrate
  + fast first paint, good SEO, fresh data   − server cost per request

SSG (Next.js, at build time):
  Pages pre-rendered to static HTML at build → served from CDN
  + fastest, cheapest, great SEO   − data is build-time stale

ISR (Next.js):
  SSG + periodic regeneration → static speed with fresh-ish data
```

| Strategy | Renders | Best for |
|---|---|---|
| CSR | in browser | dashboards behind login |
| SSR | server, per request | personalized, SEO-sensitive, fresh data |
| SSG | build time | blogs, docs, marketing |
| ISR | build + revalidate | catalogs that change occasionally |

**Hydration:** server sends HTML; React then "hydrates" it by attaching event listeners to the existing markup.

> For **postER**'s marketing/landing pages → SSG (fast, SEO). For a logged-in scheduling dashboard → CSR/SSR with auth. Pharma frontends that need SEO and fresh data → SSR.

---

## 16. Error Boundaries

Catch render-time errors in a subtree and show a fallback instead of crashing the whole app. **Must be class components** (or use `react-error-boundary`).

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error, info) { logToService(error, info); }
  render() { return this.state.hasError ? <Fallback /> : this.props.children; }
}
// usage
<ErrorBoundary><Dashboard /></ErrorBoundary>;
```

**Caveat:** error boundaries do **not** catch errors in event handlers, async code, or SSR — handle those with try/catch.

---

## 17. Common Pitfalls / Anti-Patterns

- **Missing/index keys** in lists → re-render and state bugs.
- **Mutating state/props directly** → no re-render or stale UI.
- **Missing `useEffect` deps** → stale closures; **wrong deps / object deps** → infinite loops.
- **Setting state in render** → infinite re-render.
- **Derived state stored in state** — compute it during render instead of duplicating into state.
- **Over-using Context** for fast-changing values → re-render storms.
- **Premature memoization** everywhere.
- **Huge components** — split into smaller ones.
- **`{value && <X/>}` rendering `0`** for numeric values.
- **Fetching without cleanup/cancellation** → "setState on unmounted" warnings.

---

## ⚡ Rapid-Fire Q&A

1. **What is React?** A declarative, component-based JS library for building UIs as `UI = f(state)`.
2. **Why declarative?** You describe the target UI; React computes the DOM changes — fewer bugs than manual imperative updates.
3. **What is JSX?** Sugar over `React.createElement`; HTML-like syntax that compiles to JS.
4. **Why `className` not `class`?** `class` is a reserved JS keyword.
5. **What is the Virtual DOM?** An in-memory JS tree of the UI that React diffs to compute minimal real-DOM updates.
6. **What is reconciliation?** The diffing process that matches new VDOM against old and patches the real DOM.
7. **Why are keys needed?** Stable identity for list items so React reuses nodes correctly and avoids re-render/state bugs.
8. **Why not use index as key?** Reorders/inserts shift indices, causing wrong matches and state leakage.
9. **Props vs state?** Props are read-only inputs from the parent; state is owned, mutable data managed by the component.
10. **Can you mutate state directly?** No — use the setter with a new reference, or React may skip the re-render.
11. **Rules of hooks?** Call only at the top level and only from React functions; order must be stable.
12. **`useState` functional update — why?** `setX(prev => …)` avoids stale values in async/batched updates.
13. **What does `useEffect` do?** Runs side effects after render; controlled by the dependency array.
14. **`[]` vs `[deps]` vs no array?** Once on mount / on dep change / after every render.
15. **What is cleanup for?** Tear down subscriptions, timers, requests before next effect or on unmount.
16. **Common infinite-loop cause?** Effect with no dep array (or an object dep) that sets state.
17. **`useRef` vs state?** Ref persists across renders without re-rendering; for DOM nodes and mutable non-UI values.
18. **`useMemo` vs `useCallback`?** Memoize a computed value vs memoize a function reference.
19. **When use `useCallback`?** For stable callbacks passed to `React.memo` children or used as effect deps.
20. **What is a custom hook?** A `useX` function that reuses stateful logic across components.
21. **`useContext` solves what?** Prop drilling for low-frequency global data.
22. **Controlled vs uncontrolled input?** React state is the source of truth vs the DOM holds the value (read via ref).
23. **Context vs Redux?** Context for simple low-frequency global data; Redux for large, frequently-updated, complex state.
24. **Redux flow?** dispatch(action) → reducer (pure) → new store state → subscribed components re-render.
25. **`React.memo` does what?** Skips re-render when props are shallow-equal.
26. **What causes re-renders?** State/props/context change or a parent re-rendering.
27. **What is `React.lazy`/Suspense?** Code-splitting to load components on demand with a fallback.
28. **What is an error boundary?** A class component that catches render errors in its subtree and shows a fallback.
29. **CSR vs SSR vs SSG?** Render in browser / on server per request / at build time.
30. **React vs Next.js?** React is a library; Next.js adds routing, SSR/SSG, API routes, and build tooling.
31. **Compound components?** Related components sharing implicit state via context (e.g., `Tabs`/`Tabs.Tab`) — used in retroUI.
32. **How to design a flexible component API?** Defaults + `...rest` spread + `className` merge + composition + `forwardRef` + controlled/uncontrolled.
