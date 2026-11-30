# Closures, Hoisting, and the Temporal Dead Zone

## Closures

A closure is the combination of a function and the lexical environment in which that function was created. It allows the function to continue accessing bindings from its outer scope after the outer function has finished executing.

Closures retain access to bindings, not frozen snapshots of their values. If the captured binding changes, later calls can observe the updated value.

## Common uses

- Data privacy through function-local state.
- Function factories and configurable callbacks.
- Maintaining state between calls.
- Event handlers that need access to surrounding variables.

## Hoisting

Hoisting is a useful description of how declarations are instantiated before normal statement execution. It does not mean that the source code is physically moved.

- var bindings are created and initialised to undefined.
- Function declarations are generally available before their textual position within their scope.
- let and const bindings are created but remain uninitialised until evaluation reaches the declaration.

## Temporal Dead Zone

The Temporal Dead Zone is the period between entering a scope and initialising a let or const binding. Accessing the binding during this period throws a ReferenceError.

## Classic closure loop question

A loop using var shares one function-scoped binding across iterations. Callbacks that run later can therefore observe the final value of that shared binding.

A let declaration in the loop creates per-iteration bindings, allowing each callback to retain the value associated with its iteration.

## Practice prompts

1. Explain why a closure can access a local variable after its outer function returns.
2. Does a closure capture a value or a binding?
3. Why does reading a let variable before its declaration throw?
4. Predict the output of callbacks created in loops using var and let.
5. Compare function declaration hoisting with var and let initialisation.