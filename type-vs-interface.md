# Type Aliases vs. Interfaces in TypeScript

## Introduction

TypeScript offers two ways to describe the shape of data: type aliases and interface declarations.
They tend to resemble each other, but they have different capabilities and extension behaviors.

## Detailed Explanation

The primary use of an `interface` is to specify the shape of an object and its class contract. Interfaces can be extended with extends, and they are allowed to be declared multiple times, meaning that the members of the interfaces are merged.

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
combine types using an intersection (`&`). Declaration merging is not available to re-open a type alias.

## When to Choose Each

In defining object or class contracts that can be extended, select an interface. Use a type alias when using unions, tuples, mapped types or other type operators. Either will do if the shape of the object is simple, but it is also important that it is consistent for the project.

## Conclusion

Both options are not the optimum for all. Apply interfaces to extendable object contracts and type aliases to flexible type compositions, and adhere to your team's rules.
