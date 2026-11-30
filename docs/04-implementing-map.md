# Implementing a Custom map

A useful interview exercise is implementing an array transformation method and explaining its contract.

## Basic implementation

    Array.prototype.myMap = function (callbackFn, thisArg) {
      const result = [];

      for (let i = 0; i < this.length; i++) {
        if (i in this) {
          result.push(callbackFn.call(thisArg, this[i], i, this));
        }
      }

      return result;
    };

This version deliberately checks whether the index exists. That preserves holes in the output rather than converting every missing index into an explicit undefined value.

## Callback contract

The callback receives three arguments:

1. The current element.
2. The current index.
3. The original array.

The optional thisArg supplies the callback's this value when the callback is a regular function. An arrow function keeps its lexical this and ignores a thisArg for its own this binding.

## Sparse-array behaviour

A sparse array can have a length that includes indexes with no own property. Native map skips indexes that are absent, but the property-existence check includes inherited indexed properties.

That is why the test is not simply an own-property check. The in operator checks the object and its prototype chain.

## Important production caveats

A fully spec-compatible polyfill also needs to validate the receiver, validate that the callback is callable, handle array-like receivers and length conversion, and create the result with the appropriate species behaviour. The interview implementation above focuses on the central callback and hole semantics.

## Test cases

- Empty array.
- Normal array.
- Callback receives value, index, and original array.
- thisArg with a regular function callback.
- Sparse array with a missing index.
- Sparse array whose prototype provides an indexed property.
- Callback that throws an error.

Be ready to explain why a simple push-based loop can collapse holes and why checking index in this preserves the intended positions.