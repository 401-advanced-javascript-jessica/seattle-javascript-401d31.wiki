# Prototypal Inheritance

## Delegation/Differential Inheritance

* Delegate prototype object that serves as a base for another object
* Prototype Chain

## Concatenative Inheritance

* Copying properties between objects without retaining a reference between them

## Functional Inheritance

* Can use function closure to encapsulate private data

## Object Composition

* Class inheritance: Is-A
* Object Composition: Has-A, Uses-A, or Can-Do

## Stamps

* Composable factory functions

# Objects

## Types

* String
* Number
* Boolean
* Null
* Undefined
* Object

## Built-In Objects

* String
* Number
* Boolean
* Object
* Function
* Array
* Date
* RegExpr
* Error

But in JS, these are actually just built-in functions. Each of these built-in functions can be used as a constructor (that is, a function call with the new operator )

## Contents of Objects
It's important to note that while we say "contents" which implies that these values are actually stored inside the object, that's merely an appearance. What is stored in the container are these property names, which act as pointers (technically, references) to where the values are stored.

## Duplicating Objects
it's not fully clear what, by default, should be the algorithm for the duplication.

## Immutability
It is sometimes desired to make properties or objects that cannot be changed (either by accident or intentionally). 

## Existence

The in operator will check to see if the property is in the object, or if it exists at any higher level of the [[Prototype]] chain object traversal (see Chapter 5). By contrast, hasOwnProperty(..) checks to see if only myObject has the property or not, and will not consult the [[Prototype]] chain. We'll come back to the important differences between these two operations in Chapter 5 when we explore [[Prototype]]s in detail.

#Functions

## Functional Programming

Functional programming, which is the subject of this chapter, produces abstraction through clever ways of combining functions. 

This is a special case of a general pattern: call function A, and then apply function B to the result. Composition is a common concept in mathematics. 
Functions that operate on other functions are called higher-order functions. By operating on functions, they can talk about actions on a whole new level. 