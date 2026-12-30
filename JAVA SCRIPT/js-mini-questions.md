# JavaScript Mini Questions & Answers

A quick collection of core JavaScript mini questions with concise answers and explanations.

---

### 1. What is the difference between `var`, `let`, and `const`?
**Answer:**
- `var` is function-scoped, can be re-declared and reassigned, and is hoisted with `undefined`.
- `let` is block-scoped (`{ ... }`), cannot be re-declared in the same scope, can be reassigned, and stays in the Temporal Dead Zone (TDZ) until initialized.
- `const` is block-scoped, cannot be re-declared or reassigned (though properties of a `const` object or elements of a `const` array can still be mutated).

---

### 2. What is the difference between `==` and `===`?
**Answer:**
- `==` (loose equality) performs type coercion before comparing values (`"5" == 5` is `true`).
- `===` (strict equality) checks both value and data type without type coercion (`"5" === 5` is `false`).

---

### 3. What does `typeof null` return in JavaScript, and how do you check for an array?
**Answer:**
- `typeof null` returns `"object"` (a historical JavaScript bug).
- `typeof []` also returns `"object"`. Use `Array.isArray(value)` to reliably check whether a value is an array.

---

### 4. What is the output of the following hoisting snippet?
```js
console.log(a);
var a = 10;

console.log(b);
let b = 20;
```
**Answer:**
- `console.log(a)` prints `undefined` because `var a` is hoisted and initialized to `undefined`.
- `console.log(b)` throws a `ReferenceError: Cannot access 'b' before initialization` because `let` is in the Temporal Dead Zone until its declaration line executes.

---

### 5. What is a closure? Give a short example.
**Answer:**
A closure is formed when an inner function remembers and accesses variables from its outer lexical scope even after the outer function has finished executing.

```js
function createCounter() {
  let count = 0;
  return function () {
    count += 1;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

---

### 6. What is the difference between `Array.prototype.map()` and `Array.prototype.forEach()`?
**Answer:**
- `map()` transforms each element and returns a **new array** of the same length.
- `forEach()` executes a callback for each element for side effects and always returns `undefined`.

---

### 7. How does `this` behave differently in regular functions vs arrow functions?
**Answer:**
- Regular functions get their `this` dynamically based on **how they are called** (e.g., `obj.fn()` sets `this` to `obj`).
- Arrow functions do **not** have their own `this`; they inherit `this` lexically from their enclosing scope.

---

### 8. List all falsy values in JavaScript.
**Answer:**
There are 8 falsy values in JavaScript (everything else is truthy):
`false`, `0`, `-0`, `0n` (BigInt zero), `""` (empty string), `null`, `undefined`, and `NaN`.

---

### 9. What is the output order of this async snippet?
```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```
**Answer:**
`1`, `4`, `3`, `2`.  
Synchronous code runs first (`1`, `4`), then the microtask queue (`Promise.then` → `3`), and finally the macrotask/timer queue (`setTimeout` → `2`).

---

### 10. What is the difference between a shallow copy and a deep copy?
**Answer:**
- A **shallow copy** (`{ ...obj }`, `Object.assign()`, `[...arr]`) copies only top-level properties; nested objects/arrays still share references with the original.
- A **deep copy** (`structuredClone(obj)`) recursively duplicates nested objects so changes to nested data do not affect the original.

---

### 11. What is event bubbling, and how do you stop it?
**Answer:**
Event bubbling means an event triggered on a child element propagates upward through its ancestor elements (`button` → `div` → `body` → `document`). Calling `event.stopPropagation()` stops the event from bubbling further up the DOM tree.

---

### 12. What is the difference between `document.getElementById()` and `document.querySelector()`?
**Answer:**
- `document.getElementById("title")` takes only an ID name (without `#`) and returns the matching element or `null`.
- `document.querySelector(".card")` accepts any CSS selector (`#id`, `.class`, `div > p`) and returns the **first** matching element or `null` (use `querySelectorAll()` for all matches).
