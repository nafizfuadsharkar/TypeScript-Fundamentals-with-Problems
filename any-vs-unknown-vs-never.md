# Understanding `any`, `unknown`, and `never` in TypeScript

## Introduction

The `any` , `unknown` and `never` types are very different in TypeScript. By understanding their relationship, one can make sure that code remains safe and with less effort it can be used to represent values that are not known, or situations that cannot occur.

## Detailed Explanation

We effectively disable type checking with the `any` type. We can call it without pre-checking its content as well as assign it to other types and access properties.

```ts
let value: any = "hello";
value.toFixed(); // TypeScript allows this, but it fails at runtime
```

The  `unknown` can hold a value of any type, but in TypeScript, we need to narrow or check the type of unknown to use it. This provides a safer environment for data being sent from APIs, user input or other untrusted sources.

Unlike other types, `unknown` type safety is enforced, and potentially unsafe operations are not allowed until the type of the value is checked. So, unknown is preferred when dealing with values that don't have a known type.

```ts
let input: unknown = "hello";

if (typeof input === "string") {
  console.log(input.toUpperCase());
}
```

The `never` type represents a value that may never occur. It is often used for functions that will never terminate normally (e.g. a function that always throws) and for exhaustive checks in discriminated unions.

```ts
function fail(message: string): never {
  throw new Error(message);
}
```

In the type system, always safe top type is unknown: it is safe to assign any value to it, but it cannot be safely and freely assigned to more specific types.
The bottom type is `never`: it can be assigned to any type, as there is no value of type `never`.

## Conclusion

Use `unknown` when the type of a value is not known and will have to face the validation process when it is accessed. Only use `any` when we deliberately want to ignore a check; use `never` when a value is impossible or unreachable.
