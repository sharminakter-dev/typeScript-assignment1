# How do Pick and Omit utility types prevent code duplication while creating specialized "slices" of a master interface? Discuss how this keeps your code DRY (Don't Repeat Yourself).

### Introduction:
In TypeScript, Pick and Omit helps us create new types from an existing interface without rewriting the same properties again. T
They also support the DRY (Don't Repeat Yourself) principle, which means we should avoid writing the same code multiple times and instead reuse existing code.


##### Pick 
The pick utility creates a new type by selecting a specific sets of properties from existing type. 
If we need a new type that uses only some properties from an defined type, we can simply use pick utility type to create the type from the existing type without repeating.

```
interface Person {
  id: number;
  name: string;
  email: string;
  class: number; 
  salary: number;     
}

type StudentType = Pick<Person, "id" | "name" | "class";
type TeacherType = Pick<Person, "id" | "name" | "salary>;

const student:StudentType = {
  id: 101,
  name: "John Doe",
  class: 10,
}

const teacher:TeacherType = {
  id: 111,
  name: "ABC",
  salary: 500000,
}

```


##### Omit
The Omit utility creates a new type by neglecting a specific sets of properties from existing type. 
If we need a new type that uses most of the properties from an defined type, we can simply use Omit utility type to create the type from the existing type without repeating.

```
interface User {
  id: number;
  username: string;
  email: string;
  password: string; 
}

type PublicUserType = Omit<User, 'password' | 'password'>;

const publicUser: PublicUserType = {
  id: 101,
  username: "Jhon_Doe",
};
```

##### how this keeps our code DRY

Without Pick and Omit:

- we have to manually rewrite similar interfaces
- Same properties are copied multiple times
- Any change must be updated everywhere

With Pick and Omit:

- we define  master interface
- All other types are derived from it
- No code repeatition


#### Conclusion

Pick and Omit make our TypeScript code more efficient by allowing us to reuse existing interfaces instead of duplicating them. They help us follow the DRY principle by ensuring that data structures are defined once and reused everywhere in different forms.

In short
- Pick selects required properties.
- omit removes unwanted properties.