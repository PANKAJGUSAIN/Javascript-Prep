# Scope and Lexical Environments

Scope determines where a binding can be accessed. JavaScript uses lexical scope: the structure of the source code determines the enclosing scopes.

## Main scope types

- Global scope: bindings available in the relevant global environment.
- Function scope: var bindings are scoped to the containing function.
- Block scope: let and const bindings are scoped to the nearest enclosing block.
- Module scope: top-level declarations in a module are module-scoped rather than becoming ordinary global properties.

## Lexical lookup

When an identifier is read, JavaScript searches the current lexical environment. If it is not found, lookup proceeds outward through enclosing environments. If no binding is found, a ReferenceError is thrown.

This is distinct from an object's prototype chain. Lexical scope resolves identifier bindings; prototype lookup resolves object properties.

## Shadowing

An inner scope can declare a binding with the same name as an outer binding. References inside the inner scope resolve to the inner binding, subject to declaration and initialisation rules.

## Scope versus execution context

Scope describes the visibility and resolution of bindings. An execution context is part of the runtime machinery used while code executes. They are related, but they are not interchangeable terms.

## Interview prompts

1. Why does let inside a loop behave differently from var?
2. What happens when an inner block declares a variable with the same name as an outer variable?
3. How does a function access a variable declared outside it?
4. How is lexical lookup different from prototype-chain lookup?

## Mental model

Think of lexical environments as nested boxes. Start in the innermost box and move outward until the binding is found. Do not confuse this process with searching properties on an object.