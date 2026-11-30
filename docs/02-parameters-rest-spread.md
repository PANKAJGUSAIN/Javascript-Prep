# Default Parameters, Rest, and Spread

## Default parameters

A default parameter is used when the corresponding argument is omitted or explicitly passed as undefined. It is not used for null, false, 0, or an empty string.

Defaults are evaluated when the function is called. A later parameter default can refer to an earlier parameter.

## Rest parameters

Rest syntax collects remaining arguments into a real array. It must be the final parameter in the parameter list.

Use rest when a function accepts a variable number of arguments and needs to process them as a group.

## Spread syntax

Spread expands an iterable in an argument list or array literal, and expands enumerable own properties in an object literal.

Common uses:
- Pass array elements as function arguments.
- Create a shallow array copy.
- Combine arrays.
- Create a shallow object copy.
- Override selected properties while copying an object.

## Shallow-copy warning

Spread does not recursively clone nested objects. If a copied object contains a nested object, both outer objects still refer to the same nested value unless that value is copied separately.

## Interview distinctions

- Rest collects; spread expands.
- Rest parameters produce an array.
- Array spread requires an iterable.
- Object spread copies enumerable own properties.
- A default parameter is triggered by undefined, not by every falsy value.

## Practice prompts

1. Explain the output when a defaulted parameter receives null.
2. Write a function that accepts any number of numeric arguments and returns their sum.
3. Merge two objects while ensuring the second object's properties take precedence.
4. Explain why changing a nested property in a spread copy can affect the original object.