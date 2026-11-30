# Sparse Arrays and Inherited Indexed Properties

## What is a sparse array?

A sparse array has a length that includes one or more indexes that are absent. An absent index is a hole; it is not the same thing as an own property whose value is undefined.

For example, an array can have length 3 while only indexes 0 and 2 exist.

## Reading versus checking existence

Reading a missing index usually produces undefined, but that does not prove the property exists.

- index in array checks whether the property exists on the array or anywhere on its prototype chain.
- Object.hasOwn(array, index) checks whether the array itself owns the property.
- array[index] reads the property value, including inherited values.

## Iteration behaviour

Methods such as map, forEach, and filter skip indexes that are absent according to the property-existence check. An inherited indexed property can therefore be visited.

A traditional loop from zero to length minus one executes for every numeric position. Reading array[i] can retrieve an inherited value or return undefined for a missing property.

## Why this matters for custom map

A faithful basic map implementation should check whether the index exists before invoking the callback. The in operator matches the inherited-property behaviour; an own-property-only check would behave differently.

## A useful experiment

    const prototype = { 1: "inherited" };
    const values = ["first", , "third"];
    Object.setPrototypeOf(values, prototype);

Now compare:
- values[1]
- 1 in values
- Object.hasOwn(values, 1)
- values.map((value) => value)

The inherited value can be read and the index exists in the prototype chain, even though the array does not own index 1.

## Interview takeaway

Always distinguish:
1. The index is absent.
2. The index exists with value undefined.
3. The index is inherited from the prototype chain.

Those cases can produce different results in property checks and array iteration methods.