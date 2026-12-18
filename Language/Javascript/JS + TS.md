#interview #javascript #typescript

# JS + TS Interview Notes

Related: [[React Interview Notes]]

> [!tip] How to use ⭐ = asked very often. Say each answer aloud, then type the snippet without looking.

## Contents

- [[#1. Variables and Types]]
- [[#2. Functions, Scope, Closures]]
- [[#3. this and Prototypes]]
- [[#4. Arrays and Objects]]
- [[#5. Async JavaScript]]
- [[#6. DOM and Browser]]
- [[#7. TypeScript]]
- [[#8. Coding Questions]]

---

## 1. Variables and Types

### ⭐ var vs let vs const

||var|let|const|
|---|---|---|---|
|Scope|function|block|block|
|Reassign|yes|yes|no|
|Redeclare|yes|no|no|
|Before declaration|`undefined`|error (TDZ)|error (TDZ)|

`const` stops reassignment, not mutation.

```js
const user = { name: "A" };
user.name = "B";   // OK
user = {};         // TypeError
```

### ⭐ Hoisting

Declarations are registered before code runs.

```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError (Temporal Dead Zone)
let b = 2;

sayHi();        // works: function declarations are fully hoisted
function sayHi() {}
```

### Data types

- **Primitives** (copied by value): string, number, boolean, undefined, null, bigint, symbol
- **Reference** (copied by reference): object, array, function

```js
typeof null        // "object"  (old JS bug)
typeof []          // "object"  -> use Array.isArray()
typeof undefined   // "undefined"
typeof NaN         // "number"
NaN === NaN        // false -> use Number.isNaN()
```

### ⭐ == vs ===

`==` converts types first, `===` does not. Prefer `===`.

```js
1 == "1"            // true
1 === "1"           // false
null == undefined   // true
null === undefined  // false
```

### ⭐ Truthy / falsy

Falsy: `false, 0, -0, 0n, "", null, undefined, NaN`.

> [!warning] Python difference `[]` and `{}` are **truthy** in JS.

### `||` vs `??` and `?.`

```js
0 || 10         // 10  (any falsy value)
0 ?? 10         // 0   (only null/undefined)
user?.address?.city   // undefined instead of crashing
```

### null vs undefined

`undefined`: not assigned yet. `null`: intentionally empty.

---

## 2. Functions, Scope, Closures

### Function forms

```js
function add(a, b) { return a + b; }          // declaration
const add2 = function (a, b) { return a + b; }; // expression
const add3 = (a, b) => a + b;                  // arrow
```

### ⭐ Arrow vs normal function

- Arrow has no own `this` (takes it from the surrounding scope)
- No `arguments` object
- Cannot be used with `new`

### ⭐ Closure

> [!note] Definition A function that remembers variables from its outer scope, even after the outer function has returned.

```js
function counter() {
  let count = 0;
  return () => ++count;
}
const inc = counter();
inc(); // 1
inc(); // 2
```

Uses: private data, debounce, memoization, React hooks.

### ⭐ Classic loop question

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0); // 3 3 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i), 0); // 0 1 2
```

`var` shares one `i`. `let` creates a new `i` per iteration.

### Higher-order function

Takes or returns a function: `map`, `filter`, `setTimeout`.

### Currying

```js
const mul = a => b => a * b;
mul(2)(3); // 6
```

### Default, rest, spread

```js
function f(a = 1, ...rest) {}   // rest: collects (like *args)
Math.max(...[1, 2, 3]);         // spread: expands
```

---

## 3. this and Prototypes

### ⭐ What is `this`?

Decided by **how a function is called**.

|Call|`this`|
|---|---|
|`obj.fn()`|`obj`|
|`fn()`|`undefined` (strict) or global|
|`new Fn()`|new object|
|`fn.call(x)`|`x`|
|arrow function|from outer scope|

```js
const user = {
  name: "Sam",
  hi() { return this.name; },
};
user.hi();            // "Sam"
const fn = user.hi;
fn();                 // this is lost
```

### call, apply, bind

```js
greet.call(obj, "a", "b");    // runs now, args separately
greet.apply(obj, ["a", "b"]); // runs now, args as array
const g = greet.bind(obj);    // returns new function
```

### Prototype

Every object has a hidden link to another object. Missing properties are looked up along this **prototype chain**.

### Classes

Syntax over prototypes.

```js
class Animal {
  #id = 1;                       // private
  constructor(name) { this.name = name; }
  speak() { return `${this.name} sound`; }
}
class Dog extends Animal {
  speak() { return `${super.speak()}: woof`; }
}
```

---

## 4. Arrays and Objects

### ⭐ Array methods

|Method|Returns|Mutates?|
|---|---|---|
|`map`|new array, same length|no|
|`filter`|matching items|no|
|`reduce`|single value|no|
|`find` / `findIndex`|item / index|no|
|`some` / `every`|boolean|no|
|`forEach`|undefined|no|
|`slice(start, end)`|copy of part|no|
|`splice(i, n)`|removed items|**yes**|
|`push` `pop` `shift` `unshift`|varies|**yes**|
|`sort` `reverse`|same array|**yes**|

```js
const nums = [1, 2, 3];
nums.map(n => n * 2);              // [2, 4, 6]
nums.filter(n => n > 1);           // [2, 3]
nums.reduce((sum, n) => sum + n, 0); // 6
[10, 1, 5].sort();                 // [1, 10, 5]  sorts as strings!
[10, 1, 5].sort((a, b) => a - b);  // [1, 5, 10]
```

> [!question] map vs forEach `map` returns a new array. `forEach` is only for side effects.

### Destructuring

```js
const [first, ...others] = [1, 2, 3];
const { name, age = 18, ...rest } = user;
```

### ⭐ Shallow vs deep copy

```js
const shallow = { ...obj };          // nested objects still shared
const deep = structuredClone(obj);   // fully independent
JSON.parse(JSON.stringify(obj));     // loses functions, undefined; Date becomes string
```

### Object helpers

```js
Object.keys(o); Object.values(o); Object.entries(o);
Object.freeze(o);   // shallow: no changes at top level
```

### Map and Set

```js
const unique = [...new Set([1, 1, 2])];  // [1, 2]
const m = new Map([["a", 1]]);
m.get("a");
```

`Map` allows any key type, keeps insertion order, and has `.size`.

---

## 5. Async JavaScript

### ⭐ Event loop

JS is **single-threaded**. Slow work (timers, network) is handled by the browser or Node, and callbacks wait in queues.

Order:

1. All synchronous code (call stack)
2. All **microtasks** (promise callbacks, after `await`)
3. One **macrotask** (`setTimeout`, events), then microtasks again

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// 1 4 3 2
```

### ⭐ Promise

An object for a future result: **pending → fulfilled or rejected**.

```js
const p = new Promise((resolve, reject) => {
  setTimeout(() => resolve("done"), 1000);
});
p.then(console.log).catch(console.error).finally(() => {});
```

### ⭐ async / await

Cleaner syntax for promises. An `async` function always returns a promise.

```js
async function getUser(id) {
  try {
    const res = await fetch(`/users/${id}`);
    if (!res.ok) throw new Error(res.status); // fetch does NOT reject on 404/500
    return await res.json();
  } catch (err) {
    console.error(err);
    throw err;
  }
}
```

### Promise combinators

|Method|Resolves when|Rejects when|
|---|---|---|
|`all`|all succeed|any one fails|
|`allSettled`|all finish|never|
|`race`|first settles|first settles with error|
|`any`|first success|all fail|

### Sequential vs parallel

```js
const a = await getA(); const b = await getB();       // one after another
const [x, y] = await Promise.all([getA(), getB()]);   // together, faster
```

> [!warning] `await` inside `forEach` does not wait. Use `for...of` or `Promise.all`.

### ⭐ Debounce vs throttle

- **Debounce:** run after the user stops (search box)
- **Throttle:** run at most once per interval (scroll)

---

## 6. DOM and Browser

### ⭐ Event bubbling and delegation

Events travel from the target up to parents. **Delegation:** one listener on the parent handles all children.

```js
list.addEventListener("click", e => {
  if (e.target.matches("li")) console.log(e.target.textContent);
});
```

- `e.preventDefault()`: stop default action (form reload)
- `e.stopPropagation()`: stop bubbling

### ⭐ Storage

||localStorage|sessionStorage|cookie|
|---|---|---|---|
|Lifetime|until cleared|tab session|set by expiry|
|Size|~5 MB|~5 MB|~4 KB|
|Sent to server|no|no|yes|

`HttpOnly` cookies cannot be read by JS, so they are safer for auth tokens.

### CORS

Browser rule: a page can read a response from another origin only if the server allows it (`Access-Control-Allow-Origin`).

### ES modules

```js
export default App;            // import App from "./App"
export const x = 1;            // import { x } from "./x"
```

---

## 7. TypeScript

### ⭐ Why TS?

Static types on top of JS. Errors caught at compile time, better autocomplete. Types are **removed at runtime**.

### Basics

```ts
let name: string = "A";
let ids: number[] = [1, 2];
let pair: [string, number] = ["a", 1];   // tuple
let id: string | number;                 // union
type Status = "idle" | "loading" | "done"; // literal union

function add(a: number, b = 0, c?: number): number { return a + b; }
```

### ⭐ interface vs type

```ts
interface User { id: number; name?: string; readonly role: string; }
interface Admin extends User { level: number; }

type ID = string | number;
type Admin2 = User & { level: number };
```

- `interface`: object shapes, can be extended and **merged** by redeclaring
- `type`: also unions, tuples, primitives; no merging

### ⭐ any vs unknown vs never

- `any`: turns off checking
- `unknown`: accepts anything, but you must narrow before use
- `never`: a value that can't happen (function always throws)
- `void`: function returns nothing useful

### ⭐ Narrowing

```ts
function print(v: string | number) {
  if (typeof v === "string") return v.toUpperCase();
  return v.toFixed(2);
}
```

Other ways: `instanceof`, `"key" in obj`, custom guard:

```ts
function isUser(x: any): x is User {
  return typeof x?.id === "number";
}
```

### Discriminated union

```ts
type Result =
  | { ok: true; data: string }
  | { ok: false; error: string };

function show(r: Result) {
  return r.ok ? r.data : r.error;
}
```

### ⭐ Generics

A type parameter: reusable code that keeps type information.

```ts
function first<T>(arr: T[]): T | undefined { return arr[0]; }
first([1, 2]);   // number | undefined

interface ApiResponse<T> { data: T; status: number; }

function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

### ⭐ Utility types

|Type|Effect|
|---|---|
|`Partial<T>`|all optional|
|`Required<T>`|all required|
|`Readonly<T>`|all readonly|
|`Pick<T, K>`|keep some keys|
|`Omit<T, K>`|remove some keys|
|`Record<K, V>`|object with keys K, values V|
|`ReturnType<F>`|function's return type|

```ts
type UserUpdate = Partial<Omit<User, "id">>;
const scores: Record<string, number> = { a: 1 };
```

### Others

```ts
enum Role { Admin, User }             // exists at runtime
const el = document.querySelector("input") as HTMLInputElement; // assertion
const len = user.name!.length;        // non-null assertion, use carefully
const cfg = ["a", "b"] as const;      // readonly literal types
```

> [!note] `as` does not convert or check data at runtime. Validate API data separately (for example with Zod).

`"strict": true` in `tsconfig.json` enables checks such as `strictNullChecks`.

---

## 8. Coding Questions

### Reverse string / palindrome

```js
const reverse = s => [...s].reverse().join("");
const isPal = s => s === reverse(s);
```

### Count frequency

```js
const freq = arr =>
  arr.reduce((acc, x) => {
    acc[x] = (acc[x] || 0) + 1;
    return acc;
  }, {});
```

### ⭐ Debounce

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```

### Throttle

```js
function throttle(fn, ms) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= ms) { last = now; fn(...args); }
  };
}
```

---

## Last-day checklist

- [ ] let/const/var, hoisting, TDZ
- [ ] Closures and the loop question
- [ ] `this`, arrow functions
- [ ] Event loop output questions
- [ ] Promises and async/await
- [ ] map, filter, reduce
- [ ] interface vs type, generics, utility types
- [ ] Write debounce from memory