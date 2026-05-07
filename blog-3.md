# How do Generics allow you to build reusable components and functions that stay strictly typed regardless of the data structures passed in?

### Introduction
Generics in typeScript enables us writing code that can work with variety of data types while maintaining type safety. Instead of locking code to one specific type, generics let us create reusable structures where the type is decided when the function is used.

##### Problem Without Generics
without generics , we have to duplicate functions for different data types. This leads to repeated code.

```
function identityString(value: string): string {
    return value;
}

function identityNumber(value: number): number {
    return value;
}
```

""Issue with this"":
- Same logic repeated multiple times
- Hard to maintain
- Difficult to scale when new types are added

##### Generics
Generics solve this problem by introducing a type placeholder that represents any type.

```
function identity<T>(value: T): T {
    return value;
}
```

now this one function can work with multiple data types

```
identity<string>("hello");
identity<number>(10);
```

##### Type Safety with Constraints

Generics can also be used with constraints. Without constraints, TypeScript does not allow unsafe operations.

```
function printLength<T>(value: T) {
    console.log(value.length); 
}
```
this gives an error.To fix this we can use constraint with generics

```
function printLength<T extends { length: number }>(value: T) {
    console.log(value.length);
}
```

#### Conclusion

Generics make TypeScript powerful by combining flexibility and strict type safety. They help developers:
- Write reusable functions and components
- Avoid repetitive code
- Maintain strict type checking
- Adapt to different data structures automatically

This balances the reuse and safety makes generics one of the most important features in TypeScript.