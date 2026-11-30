# The this Keyword

For ordinary functions, this is determined by how the function is called, not simply where it was defined.

## Common call forms

### Plain function call

In strict mode, this is undefined. In non-strict browser scripts, it may be the global object.

### Method call

When a function is called as object.method(), this refers to the object immediately to the left of the call.

Extracting the method into a variable and calling it as a plain function loses that receiver.

### Constructor call

Calling a function with new creates an instance and binds this to that new object while the constructor runs.

### Explicit binding

call and apply invoke a function immediately with a chosen this value. bind returns a new function with this fixed for ordinary calls.

### Arrow functions

Arrow functions do not create their own this. They capture this from the surrounding lexical context. call, apply, and bind cannot replace an arrow function's lexical this.

## A reliable debugging method

When asked to predict this:

1. Identify whether the function is an arrow or an ordinary function.
2. If ordinary, inspect the call expression.
3. Check whether it is a plain call, method call, constructor call, or explicitly bound call.
4. Consider strict mode for plain calls.
5. Do not infer this from the object's source-code nesting.

## Interview prompts

- What happens when a method is assigned to a variable and called?
- Why does an arrow callback often work naturally inside a class method?
- Can bind change an arrow function's this?
- What is the difference between a method's location and its call site?