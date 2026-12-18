#interview #react

# React Interview Notes (Easy to Medium)

Related: [[JS-TS Interview Notes]]

> [!tip] ⭐ = asked very often

## Contents

- [[#1. Core Ideas]]
- [[#2. Components, Props, State]]
- [[#3. Rendering]]
- [[#4. Hooks]]
- [[#5. Forms and Data Fetching]]
- [[#6. State Sharing and Routing]]
- [[#7. Performance]]
- [[#8. React with TypeScript]]
- [[#9. Coding Tasks]]
- [[#10. Rapid Fire]]

---

## 1. Core Ideas

### ⭐ What is React?

A JavaScript library for building UIs from reusable **components**. It is declarative: you describe the UI for a given state, and React updates the DOM.

`UI = f(state)`

### ⭐ JSX

HTML-like syntax that compiles to JavaScript function calls.

- Return one root (use a fragment `<>...</>`)
- `className`, `htmlFor`, camelCase events (`onClick`)
- `{}` for JavaScript expressions

### ⭐ Virtual DOM and reconciliation

1. State changes, component re-renders
2. React builds a new element tree
3. It compares it with the previous one (**diffing**)
4. Only the changed parts are applied to the real DOM

**Fiber** is React's internal engine that can split and prioritise rendering work.

---

## 2. Components, Props, State

### Function component

```jsx
function Greeting({ name = "Guest" }) {
  return <h1>Hello, {name}</h1>;
}
```

Names must start with a capital letter.

### ⭐ Props vs State

||Props|State|
|---|---|---|
|Owned by|parent|component itself|
|Can change it|no (read-only)|yes, via setter|
|Change causes re-render|yes, parent re-renders|yes|

### children

```jsx
function Card({ children }) { return <div className="card">{children}</div>; }
<Card><p>Hi</p></Card>
```

### ⭐ Child to parent communication

Parent passes a function, child calls it.

```jsx
function Parent() {
  const [value, setValue] = useState("");
  return <Child onSelect={setValue} />;
}
const Child = ({ onSelect }) => <button onClick={() => onSelect("A")}>Pick</button>;
```

### Lifting state up

If two siblings need the same data, move the state to their common parent.

### Class vs function components

Function components with hooks are the standard. Classes use `this.state` and lifecycle methods. Error boundaries still need a class (or a library).

---

## 3. Rendering

### ⭐ When does a component re-render?

- Its state changes
- Its parent re-renders
- A context it consumes changes

### ⭐ Never mutate state

React compares by reference.

```js
items.push(x); setItems(items);       // wrong: same reference
setItems([...items, x]);              // add
setItems(items.filter(i => i.id !== id));                  // remove
setItems(items.map(i => i.id === id ? { ...i, done: true } : i)); // update
setUser({ ...user, name: "B" });      // object
```

### ⭐ State updates are batched

```js
// count is 0
setCount(count + 1);
setCount(count + 1);     // result: 1

setCount(c => c + 1);
setCount(c => c + 1);    // two updates: +2
```

State is a snapshot for each render. It does not change immediately after calling the setter.

### Conditional rendering

```jsx
{isLoading ? <Spinner /> : <List />}
{error && <p>{error}</p>}
{items.length > 0 && <List />}   // "items.length &&" would print 0
```

### ⭐ Keys

```jsx
{users.map(u => <li key={u.id}>{u.name}</li>)}
```

Keys help React identify items between renders. Use a stable unique ID. Index as key causes bugs when the list is reordered, filtered or inserted into.

Changing a component's `key` resets its state.

---

## 4. Hooks

### ⭐ Rules of hooks

1. Call only at the top level (not in loops, conditions, nested functions)
2. Call only from components or custom hooks

Why: React tracks hooks by call order.

### ⭐ useState

```jsx
const [count, setCount] = useState(0);
const [data] = useState(() => expensiveInit()); // runs only on first render
```

### ⭐ useEffect

Syncs a component with something outside React: API, timer, subscription.

```js
useEffect(() => { ... });          // after every render
useEffect(() => { ... }, []);      // after mount
useEffect(() => { ... }, [id]);    // mount + when id changes
```

Cleanup runs before the next effect and on unmount:

```js
useEffect(() => {
  const t = setInterval(() => setSec(s => s + 1), 1000);
  return () => clearInterval(t);
}, []);
```

> [!note] Strict Mode In development, effects mount, clean up and mount again to expose missing cleanup.

### Lifecycle mapping

|Class|Hook|
|---|---|
|componentDidMount|`useEffect(fn, [])`|
|componentDidUpdate|`useEffect(fn, [dep])`|
|componentWillUnmount|cleanup function|

### When you don't need an effect

```js
// derive during render instead of storing in state
const fullName = `${first} ${last}`;
```

Logic caused by a click belongs in the event handler.

### ⭐ useRef

Holds a value that persists across renders and **does not** cause a re-render.

```jsx
const inputRef = useRef(null);
<input ref={inputRef} />
<button onClick={() => inputRef.current.focus()}>Focus</button>
```

### ⭐ useMemo vs useCallback

```js
const total = useMemo(() => heavySum(items), [items]); // caches a VALUE
const onSave = useCallback(() => save(id), [id]);      // caches a FUNCTION
```

Use them only when there is a real cost. `useCallback` helps mostly when passing functions to memoized children.

### ⭐ useContext

Reads shared data without passing props through every level.

```jsx
const ThemeContext = createContext("light");

<ThemeContext.Provider value="dark"><App /></ThemeContext.Provider>

const theme = useContext(ThemeContext);
```

### useReducer

For state with several related transitions.

```js
function reducer(state, action) {
  switch (action.type) {
    case "inc": return { count: state.count + 1 };
    case "reset": return { count: 0 };
    default: return state;
  }
}
const [state, dispatch] = useReducer(reducer, { count: 0 });
dispatch({ type: "inc" });
```

### ⭐ Custom hooks

A function starting with `use` that reuses stateful logic. Each caller gets its own state.

```js
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn(v => !v);
  return [on, toggle];
}
```

---

## 5. Forms and Data Fetching

### ⭐ Controlled vs uncontrolled

- **Controlled:** value lives in React state
- **Uncontrolled:** value lives in the DOM, read with a ref

```jsx
function Login() {
  const [email, setEmail] = useState("");
  const submit = e => {
    e.preventDefault();
    console.log(email);
  };
  return (
    <form onSubmit={submit}>
      <input value={email} onChange={e => setEmail(e.target.value)} />
      <button>Login</button>
    </form>
  );
}
```

### ⭐ Fetching data

Handle loading, error and stale requests.

```jsx
function User({ id }) {
  const [user, setUser] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    setError(null);

    fetch(`/api/users/${id}`, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error("Request failed");
        return res.json();
      })
      .then(data => { setUser(data); setLoading(false); })
      .catch(err => {
        if (err.name === "AbortError") return;
        setError(err.message);
        setLoading(false);
      });

    return () => controller.abort();
  }, [id]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;
  return <h2>{user.name}</h2>;
}
```

In real projects, libraries such as TanStack Query handle caching and retries.

---

## 6. State Sharing and Routing

### ⭐ Prop drilling

Passing props through components that don't use them. Fix with composition, Context, or a state library.

### Context vs Redux

||Context|Redux Toolkit / Zustand|
|---|---|---|
|Good for|theme, auth user, language|large, frequently changing state|
|Re-renders|all consumers|only those using the changed slice (with selectors)|

**Redux flow:** UI dispatches **action** → **reducer** updates **store** → UI reads with a **selector**.

### React Router basics

```jsx
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/users/:id" element={<User />} />
  </Routes>
</BrowserRouter>
```

- `useParams()` reads `:id`
- `useNavigate()` navigates in code
- `<Link to="/">` changes page without reload

### SPA, CSR, SSR

- **SPA:** one HTML page, JS swaps views
- **CSR:** browser builds the UI
- **SSR:** server sends rendered HTML, then **hydration** attaches events (Next.js)

---

## 7. Performance

### ⭐ How to optimise

- `React.memo`: skip re-render if props are the same (shallow compare)
- `useMemo` / `useCallback`: keep values and functions stable
- Keep state close to where it's used
- Stable keys
- List virtualization for huge lists
- Lazy loading

```jsx
const Row = React.memo(function Row({ item, onClick }) { /* ... */ });

const Settings = lazy(() => import("./Settings"));
<Suspense fallback={<p>Loading...</p>}><Settings /></Suspense>
```

> [!note] React Compiler Newer setups can use it to memoize automatically. Still know the manual way.

### Error boundary

Catches render errors in its child tree and shows fallback UI. It does not catch errors in event handlers or async code.

### Good to name (React 19)

`use`, Actions, `useActionState`, `useOptimistic`, and `ref` as a normal prop.

---

## 8. React with TypeScript

```tsx
type ButtonProps = {
  label: string;
  variant?: "primary" | "secondary";
  onClick: () => void;
  children?: React.ReactNode;
};

function Button({ label, variant = "primary", onClick }: ButtonProps) {
  return <button className={variant} onClick={onClick}>{label}</button>;
}

const [user, setUser] = useState<User | null>(null);
const ref = useRef<HTMLInputElement>(null);

const onChange = (e: React.ChangeEvent<HTMLInputElement>) => {};
const onSubmit = (e: React.FormEvent<HTMLFormElement>) => {};
```

---

## 9. Coding Tasks

> [!important] Practise these without AI Counter, todo list, search filter, fetch and display, `useDebounce`.

### Todo list

```jsx
function Todos() {
  const [text, setText] = useState("");
  const [todos, setTodos] = useState([]);

  const add = e => {
    e.preventDefault();
    if (!text.trim()) return;
    setTodos([...todos, { id: crypto.randomUUID(), text }]);
    setText("");
  };

  return (
    <>
      <form onSubmit={add}>
        <input value={text} onChange={e => setText(e.target.value)} />
        <button>Add</button>
      </form>
      <ul>
        {todos.map(t => (
          <li key={t.id}>
            {t.text}
            <button onClick={() => setTodos(todos.filter(x => x.id !== t.id))}>X</button>
          </li>
        ))}
      </ul>
    </>
  );
}
```

### ⭐ useDebounce and search filter

```jsx
function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return debounced;
}

function Search({ items }) {
  const [query, setQuery] = useState("");
  const q = useDebounce(query);
  const results = items.filter(i => i.toLowerCase().includes(q.toLowerCase()));
  return (
    <>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <ul>{results.map(r => <li key={r}>{r}</li>)}</ul>
    </>
  );
}
```

---

## 10. Rapid Fire

> [!question]- Why is my state old right after setting it? The current render keeps its snapshot. The new value appears on the next render.

> [!question]- Why does my effect loop forever? It sets state and its dependencies change every render (missing array, or a new object each time).

> [!question]- What is a stale closure? A callback still holding values from an old render. Fix with correct dependencies or a functional update.

> [!question]- useRef vs useState? Both persist. Only state triggers a re-render.

> [!question]- What is a Higher-Order Component? A function that takes a component and returns an enhanced one. Hooks replaced most uses.

> [!question]- What are synthetic events? React's cross-browser wrapper around native events.

> [!question]- Element vs component? An element is an object describing UI. A component is a function that returns elements.

---

## Last-day checklist

- [ ] Virtual DOM and keys
- [ ] Props vs state, immutable updates
- [ ] useEffect dependencies and cleanup
- [ ] useRef, useMemo, useCallback, useContext
- [ ] Controlled forms
- [ ] Build the todo list in 15 minutes
- [ ] Explain one React feature from your own project