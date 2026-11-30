# Arrays and Objects

## Arrays are objects

An array is a specialised object with indexed properties and a length property. Its indexes are property keys, and its prototype chain provides inherited behaviour such as array methods.

The length property is one greater than the highest array index in the array's own indexed properties. Assigning a larger index can increase length; reducing length can remove indexed properties at or above the new length.

## Common array operations

Know the behaviour and mutation characteristics of these methods:

| Method | Mutates receiver? | Purpose |
|---|---|---|
| map | No | Transform visited elements into a new array |
| filter | No | Keep elements that pass a test |
| forEach | No new result array | Perform an action for each visited element |
| reduce | No, by itself | Accumulate a result |
| push / pop | Yes | Add or remove at the end |
| shift / unshift | Yes | Remove or add at the beginning |
| slice | No | Return a shallow portion |
| splice | Yes | Remove, replace, or insert |

## Objects

Objects store properties. A property can be accessed with dot notation when its name is a valid identifier, or bracket notation for dynamic keys and names that are not identifiers.

Property lookup checks the object itself first, then follows its prototype chain.

## Copying

Object assignment copies a reference, not the object. Spread and Object.assign create shallow copies. Nested references remain shared.

## Iteration details

Array iteration methods such as map and forEach generally check whether an index exists before invoking the callback. This matters for sparse arrays and inherited indexed properties. A plain for loop that reads array[i] behaves differently because it reads the property value directly.

## Practice prompts

1. Which of the listed methods mutate the original array?
2. Explain the difference between slice and splice.
3. Why can two variables assigned the same object observe each other's mutations?
4. How does an inherited property affect array index lookup?