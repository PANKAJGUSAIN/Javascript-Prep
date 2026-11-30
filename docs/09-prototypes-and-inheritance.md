# Prototypes and Prototypal Inheritance

JavaScript objects can delegate property lookup to another object through their internal prototype link.

## Constructor.prototype

For a normal constructor function, its prototype property is the object that will become the prototype of instances created with new Constructor(), unless the constructor explicitly returns another object.

## Instance prototype

Object.getPrototypeOf(instance) returns the instance's actual prototype object. The legacy __proto__ accessor commonly exposes the same link, but Object.getPrototypeOf is the preferred inspection API.

These expressions refer to different things:

- Constructor.prototype: a property on the constructor function.
- Object.getPrototypeOf(instance): the prototype link of a particular instance.

## Property lookup

When reading instance.someProperty:

1. JavaScript checks the instance's own properties.
2. If not found, it checks the instance's prototype.
3. It continues along the prototype chain.
4. If no property is found, the result is undefined.

An inherited property is not automatically an own property of the instance.

## Shared methods

Placing methods on Constructor.prototype allows instances to share the same method function rather than each receiving a separate copy.

## Classes

Class syntax uses the prototype system. Instance methods are placed on the class prototype; static methods are properties of the class constructor itself.

## instanceof

For ordinary constructor functions, instance instanceof Constructor checks whether Constructor.prototype appears in the instance's prototype chain. It is not simply a check of the instance's constructor property.

## Practice prompts

- Compare Constructor.prototype with Object.getPrototypeOf(instance).
- Explain why changing a prototype can affect property lookup on existing objects.
- Distinguish an own property from an inherited property.
- Explain how instanceof relates to the prototype chain.