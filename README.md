# JavaScript Interview Preparation

A structured, interview-focused record of the JavaScript concepts I am studying, the examples we have worked through, and the questions used to check understanding.

## Learning approach

- Learn one concept at a time.
- Understand the execution model before memorising outputs.
- Predict the output of short snippets before running them.
- Practise implementation questions and explain the reasoning out loud.
- Revisit confusing concepts with small examples.

## Topics covered

### 1. JavaScript fundamentals

- `var`, `let`, and `const`
- Scope and reassignment
- Primitive values and reference values
- Type coercion and equality
- Default parameters
- Rest and spread syntax

### 2. Arrays and objects

- Array and object fundamentals
- Iteration and callback-based methods
- How array methods behave
- Implementing a custom `myMap` method
- Callback arguments: value, index, and original array
- Passing a `thisArg` to callbacks

Example implementation discussed:

```js
Array.prototype.myMap = function (callbackFn, thisArg) {
  const result = [];

  for (let i = 0; i < this.length; i++) {
    result.push(callbackFn.call(thisArg, this[i], i, this));
  }

  return result;
};
```

A further point to understand when implementing array methods is the difference between an empty slot (a hole) and an inherited indexed property. The native array iteration methods can visit an index supplied through the prototype chain.

### 3. The `this` keyword

- How `this` is determined by the call site
- Regular function calls
- Method calls
- Explicit binding with `call`, `apply`, and `bind`
- Constructor calls with `new`
- How `thisArg` works with callbacks

### 4. Scope, closures, and hoisting

- Global, function, and block scope
- Lexical scope
- Scope-chain lookup
- Closures and retained lexical environments
- Hoisting
- Temporal Dead Zone
- Differences in how `var`, `let`, and `const` are initialised

### 5. Prototypes and prototypal inheritance

- Objects and their prototype links
- `Constructor.prototype` versus an instance's `__proto__`
- `Object.getPrototypeOf()`
- Prototype-chain lookup
- Inherited properties
- How arrays participate in prototype-chain lookup
- Sparse arrays and inherited numeric properties

Important distinction:

- `User.prototype` is the object used as the prototype for instances created with `new User()`.
- `Object.getPrototypeOf(user)` (commonly exposed as `user.__proto__`) returns the prototype of that particular instance.

### 6. Classes and the `new` operator

- JavaScript classes as syntax built on prototypes
- Constructor execution
- Instance properties and prototype methods
- Static methods versus instance methods
- The role of `new`
- The relationship between instances and `Constructor.prototype`
- The `instanceof` operator

The main steps of a constructor call with `new`:

1. Create a new object.
2. Link the new object's prototype to the constructor's `prototype`.
3. Call the constructor with `this` referring to the new object.
4. Return the object, unless the constructor explicitly returns another object.

## 7. Asynchronous JavaScript — in progress

This is a major interview topic. The study sequence is:

1. Synchronous execution and the call stack
2. Browser APIs / host environment
3. Callback queue (task or macrotask queue)
4. Event loop
5. Microtask queue
6. Promises
7. `async` / `await`
8. Error handling with `try` / `catch` and promise rejection
9. Predicting execution order in mixed synchronous, promise, and timer examples

Key execution model to practise:

```text
Synchronous JavaScript
        |
        v
    Call stack
        |
        v
Host APIs handle timers and other async work
        |
        v
Tasks and microtasks become ready
        |
        v
Event loop schedules work when the stack is clear
```

Important interview distinction: promise callbacks (`then` / `catch` / `finally`) are queued as microtasks, while timer callbacks such as `setTimeout` are tasks. After the current synchronous work completes, the runtime drains the microtask queue before moving on to the next task.

## Practice format

For output-based questions:

1. Predict the output without executing the code.
2. Identify the current call stack and relevant queues.
3. Explain why each line runs in that order.
4. Check the answer and correct the mental model if needed.

For implementation questions:

1. Clarify the expected behaviour and edge cases.
2. Write the simplest correct implementation.
3. Test normal inputs and boundary cases.
4. Explain time and space complexity when relevant.

## Progress snapshot

| Area | Progress |
|---|---|
| Fundamentals, arrays, and objects | Studied and practised |
| `this`, call, apply, and bind | Studied and practised |
| Scope, closures, and hoisting | Studied; continue revising |
| Prototypes and inheritance | Studied and practised |
| Classes, `new`, and `instanceof` | Studied and practised |
| Asynchronous JavaScript | Currently working through |

This README is a living study log. New topics and examples should be added as they are actually covered.
