# call, apply, and bind

These methods let code control the this value used by an ordinary function.

## call

call invokes the function immediately. The first argument is the desired this value; the remaining arguments are passed individually.

## apply

apply also invokes immediately, but the function arguments are supplied as an array or array-like value.

## bind

bind does not invoke the original function immediately. It returns a new function with this fixed and, optionally, some leading arguments pre-filled.

## Comparison

| Method | Invokes immediately? | Argument style |
|---|---|---|
| call | Yes | Individual arguments |
| apply | Yes | Array or array-like |
| bind | No | Individual preset arguments |

## Example

    function introduce(greeting, punctuation) {
      return greeting + ", " + this.name + punctuation;
    }

    const person = { name: "Asha" };

    introduce.call(person, "Hello", "!");
    introduce.apply(person, ["Hello", "!"]);

    const greetPerson = introduce.bind(person, "Hello");
    greetPerson("!");

The first two calls return a string immediately. The bound function can be called later.

## Relationship with new

A function returned by bind can still be used as a constructor in relevant cases. When invoked with new, the newly constructed instance supplies this; the bound this value is ignored. Preset arguments remain useful.

## Common mistakes

- Thinking bind invokes the function immediately.
- Passing an array to call and expecting it to spread automatically.
- Expecting call or bind to override lexical this in an arrow function.
- Forgetting that a bound function is a new function value.

## Practice

Explain which method you would use for immediate invocation, argument-list forwarding, and creating a reusable callback with a fixed receiver.