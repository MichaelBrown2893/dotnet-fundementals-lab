# Value Types vs Reference Types

## Purpose

This project demonstrates how value types and reference types behave differently when assigned, copied, mutated, compared, and passed into methods.

## Scope

This project focuses on the core differences between value types and reference types in C#.

It covers:

- Value types
- Reference types
- `class`
- `struct`
- `record`
- `record struct`
- Assignment behaviour
- Mutation behaviour
- Passing arguments by value
- Passing arguments by reference using `ref`
- Equality basics

It intentionally avoids deeper runtime topics such as:

- Garbage collection
- `IDisposable`
- Stack vs heap internals
- Boxing and unboxing
- Performance benchmarking
- Threading
- Immutability as a full topic

Those concepts are covered separately in later examples.

## Key Idea

A value type variable contains its value directly.

A reference type variable contains a reference to an object.

This affects what happens when variables are assigned, copied, mutated, compared, or passed into methods.

## Learning Outcomes

After running this example, you should understand that:

- A `class` is a reference type.
- A `struct` is a value type.
- A `record class` is a reference type with value-based equality by default.
- A `record struct` is a value type with value-based equality by default.
- Assigning a class variable copies the reference, not the object.
- Assigning a struct variable copies the value.
- Method arguments are passed by value by default.
- For reference types, the copied value is the reference.
- For value types, the copied value is the actual value.
- `ref` allows a method to work with the original variable.
- Equality behaves differently depending on the type being used.

## Concepts Demonstrated

- Value types
- Reference types
- `class`
- `struct`
- `record`
- `record struct`
- Pass by value
- Pass by reference
- Mutation behaviour
- Equality basics

## Demo Sections

The console application is split into the following sections:

```text
1. Class assignment copies the reference
2. Struct assignment copies the value
3. Passing a class to a method
4. Passing a struct to a method
5. Passing a struct by ref
6. Class equality vs record equality
7. Struct equality vs record struct equality
