# Classes, new, and instanceof

## Classes are built on prototypes

JavaScript class syntax provides a clearer way to define constructors and prototype methods. It does not replace the prototype system.

## Constructor and instance methods

The constructor runs when an instance is created. Assignments made through this in the constructor usually create own instance properties.

Methods declared in the class body are placed on the class prototype and are shared by instances.

## Static methods

A static method belongs to the class constructor itself, not to instances. It is called on the class and is commonly used for utility operations or factory methods related to that class.

## What new does

For a normal constructor call, new broadly performs these steps:

1. Creates a fresh object.
2. Links that object's prototype to the constructor's prototype.
3. Calls the constructor with this set to the new object.
4. Returns the new object, unless the constructor explicitly returns another object.

A constructor that returns a primitive does not replace the newly created object.

## instanceof

For ordinary constructors, instanceof checks whether the constructor's prototype object occurs in the instance's prototype chain.

This means it is possible for instanceof to be true even if the instance's constructor property was changed. The prototype chain is the key relationship.

## Interview prompts

- What is the difference between an instance method and a static method?
- Where are class methods stored?
- What does new do before and after calling the constructor?
- What happens if a constructor returns an object?
- Why is instanceof a prototype-chain check rather than a simple constructor-property comparison?