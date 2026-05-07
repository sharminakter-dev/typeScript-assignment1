# Why is any labeled a "type safety hole," and why is unknown the safer choice for handling unpredictable data? Explain the concept of type narrowing. 

### Introduction:
"any" and "unknown" are both "type" in typescript that define and shape behavior of variables. However, they behave very differently in terms of safety.


##### Any:
Any allows us to assign any types of data in a variable,

###### Why any is unsafe?
when a variable is typed as any, TypeScript disables type checking for that variable.
As a result, the code editor allows us to use any method on that variable even if the method does not exist for that type of value. This can often lead to bugs.
 Thats why any labeled a "type safety hole".

```
let variable:any = "hello";
variable.toFixed();
```

even though string does not have toFixed() method, TypeScript still allows it because the variable is typed as any. But later when we run the programme it will give us TypeError.

##### Unknown
It also can hold values of any data type, , just like any. Its a more stricter than any

###### Why unknown is safer?
however, unlike any TypeScript doesnot allows us to use methods on unknown data type.Before using the value, we first must narrow its type.

This makes unknown much safer that any with unpredictable data.

```
let variable:unknown = "hello";

if (typeof variable === "number") {
    variable.toFixed();
}
```

**Type Narrowing**: Its a way of reducing a broad type of data into more specific type. We use type narrowing with unpredictable data to avoid errors.
First, we narrow the type using checks like typeof, then we can saftely use its method. 

```
let variable:unknown = "hello";

if (typeof variable === "number") {
    variable.toFixed(); 
}
if (typeof variable === "string") {
    variable.toUpperCase(); 
}
```

#### Conclusion
any is considered unsafe because it does not allow type checking completely, allowing invalid operations that can cause runtime errors. This is why it is called a type safety hole.

On the other hand, unknown is safer because it forces us to check the type before using the value.

Type narrowing plays a key role in this safety measurement by shortening broad types into specific ones, allowing TypeScript to safely verify correct usage before execution.