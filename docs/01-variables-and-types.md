# Variables and Types

## var, let, and const

| Declaration | Scope | Redeclaration in same scope | Reassignment |
|---|---|---|---|
| var | Function (or global) | Yes | Yes |
| let | Block | No | Yes |
| const | Block | No | No |

Use let when a binding must be reassigned and const by default when it does not. const prevents rebinding; it does not make an object or array immutable.

## Hoisting preview

Declarations are processed before execution, but they are not all initialised in the same way. A var binding is initialised to undefined. let and const bindings exist in the scope but cannot be accessed before their declaration is evaluated; this period is the Temporal Dead Zone.

## Primitive and reference values

Primitive values include string, number, bigint, boolean, undefined, symbol, and null. Objects, including arrays and functions, are reference values.

Assigning a primitive copies its value. Assigning an object copies the reference, so two variables can refer to the same object.

## Equality and coercion

- === compares without performing the usual type conversion.
- == may coerce operands before comparing.
- Prefer strict equality unless coercion is intentional and understood.
- Truthiness is relevant in conditions; values such as 0, "", null, undefined, NaN, and false are falsy.

## Interview checks

1. Why can a const object have one of its properties changed?
2. What is the difference between function scope and block scope?
3. Why does accessing a let binding before its declaration throw?
4. What is the difference between copying an object and cloning it?

## Practice

Predict each result and explain the binding or value involved:

- Declare a const object, mutate a property, then attempt to reassign the variable.
- Assign one object variable to another and mutate through the second variable.
- Compare 0 with false using == and ===.