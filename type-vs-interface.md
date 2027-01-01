# Type Aliases vs. Interfaces in TypeScript

## Introduction

TypeScript offers two ways to describe the shape of data: type aliases and interface declarations.
They tend to resemble each other, but they have different capabilities and extension behaviors.

## Detailed Explanation

An `interface` is mainly used to describe object shapes and class
contracts. Interfaces can be extended using `extends`, and they support
declaration merging: when an interface name is used more than once, TypeScript
combines its members.

```ts
interface User {
  name: string;
}

interface User {
  age: number;
}

const person: User = { name: "Mina", age: 22 };
```

A type alias can be used to name virtually any type, such as primitives, unions,
tuples, intersections, and function types. For example:

```ts
type ID = string | number;
type Point = [number, number];

type Admin = User & { role: "admin" };
```

Both forms are used to describe object types and can be extended in various
ways. An interface can extend another interface, and a type alias can
combine types using an intersection (`&`). A type alias cannot be
reopened using declaration merging.

## When to Choose Each

Choose an interface when describing an object or class contract that may
be extended, particularly in public APIs. Choose a type alias
when using unions, tuples, mapped types or other type operators.
If the shape of the object is simple, either will work;
consistency within a project is also important.

## Conclusion

Neither choice is the “best” for everyone. Use interfaces for extensible object contracts and type aliases for flexible type compositions, and
follow your team's rules.
