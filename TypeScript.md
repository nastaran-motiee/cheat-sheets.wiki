# Resources for TypeScript

# What is TypeScript?
[TypeScript](https://www.typescriptlang.org/) is a statically typed superset of JavaScript that compiles to plain JavaScript. It is designed for the development of large applications and transcompiles to JavaScript.

#

> [!NOTE]
>  As TypeScript is a superset of JavaScript, existing JavaScript programs are also valid TypeScript programs.


# Cheat Sheets

![TypeScript Classes](./images/TypeScript/TypeScriptClasses.png)

---
![TypeScript Types](./images/TypeScript/TypeScriptTypes.png)
---

![TypeScript Interfaces](./images/TypeScript/TypeScriptInterfaces.png)

---
![TypeScript Control Flow Analysis](./images/TypeScript/TypeScriptControlFlowAnalysis.png)

# Primitive Types
TypeScript has the following primitive types:

| Type      | Description                   |
| --------- | ----------------------------- |
| number    | Represents numbers            |
| string    | Represents text               |
| boolean   | Represents true or false      |
| null      | Represents a null value       |
| undefined | Represents an undefined value |
| symbol    | Represents a unique value     |
| bigint    | Represents large integers     |

# Complex Types

TypeScript also has the following complex types:

| Type   | Description                          |
| ------ | ------------------------------------ |
| Array  | Represents an array of elements      |
| Tuple  | Represents a fixed-length array      |
| Enum   | Represents a set of named constants  |
| Any    | Represents any value                 |
| Void   | Represents the absence of a value    |
| Never  | Represents a value that never occurs |
| Object | Represents any non-primitive type    |

# Functions
TypeScript has the following types of functions:

| Type                 | Description                                                  |
| -------------------- | ------------------------------------------------------------ |
| Named Function       | A function that has a name                                   |
| Anonymous Function   | A function that does not have a name                         |
| Arrow Function       | A function that uses the arrow (=>) syntax                   |
| Constructor Function | A function that creates an object                            |
| Method               | A function that is a property of an object                   |
| Callback Function    | A function that is passed as an argument to another function |
| Recursive Function   | A function that calls itself                                 |

# Classes
TypeScript has the following types of classes:

| Type           | Description                                               |
| -------------- | --------------------------------------------------------- |
| Class          | A blueprint for creating objects                          |
| Constructor    | A special method that is called when an object is created |
| Property       | A value that is associated with an object                 |
| Method         | A function that is associated with an object              |
| Inheritance    | The ability to create a new class from an existing class  |
| Abstract Class | A class that cannot                                       |


# Type Aliases

We can create new types using the `type` keyword. 

> [!NOTE]
> By convention, type aliases are started with a capital letter.


**Example:**
```typescript
type Point = {
    x: number;
    y: number;
};
```

# Interfaces
An interface declaration is another way to name an object type:
    
```typescript
interface Point {
    x: number;
    y: number;
}
```

# [Differences between Type Aliases and Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)
Type aliases and interfaces are very similar, and in many cases you can choose between them freely. Almost all features of an interface are available in type, **the key distinction is that a type cannot be re-opened to add new properties vs an interface which is always extendable**.


# Optional Properties
We can make properties optional by adding a `?` after the property name.

**Example:**
```diff & typescript
type Point {
    x: number;
-   y: number;
+   y?: number; //Optional property
}
```

But using optional properties comes with the price of reduced type safety.

**Example**:
```typescript
type Address = {
    street: string
    city: string
    country: string
}

type Person = {
    name: string
    age: number
    isStudent: boolean
    address?: Address
}

let person1: Person = {
    name: "Joe",
    age: 42,
    isStudent: true,
}

let person2: Person = {
    name: "Jill",
    age: 66,
    isStudent: false,
    address: {
        street: "123 Main",
        city: "Anytown",
        country: "USA"
    }
}

function displayInfo(person) {
```
```diff
}
-    console.log(`${person.name} lives at ${person.address.street}`) //This line will throw an error  

+    // We can fix this issue by adding a ? after address (Optional chaining)
+    console.log(`${person.name} lives at ${person.address?.street}`) //This line will not throw an error
}
```
```typescript
displayInfo(person1)
```

The error will be:
```sh
! TypeError: Cannot read properties of undefined (reading 'street')
! TypeError: Cannot read properties of undefined (reading 'street')
! TypeError: Cannot read properties of undefined (reading 'street')
```

# Throw an Error
We can throw an error using the `throw` keyword.

**Example:**
```diff
function completeOrder(orderId: number) {
    const order = orderQueue.find(order => order.id === orderId)
    if (!order) {
-        console.error(`${orderId} was not found in the orderQueue`)
-        return
+        throw new Error(`${orderId} was not found in the orderQueue`) //Throw an error if order is not found. This will stop the execution of the function.
    }
    order.status = "completed"
    return order
}
```

# [Literal Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types)

In addition to the general types string and number, we can refer to specific strings and numbers in type positions.

One way to think about this is to consider how JavaScript comes with different ways to declare a variable. Both var and let allow for changing what is held inside the variable, and const does not. This is reflected in how TypeScript creates types for literals.

It’s not much use to have a variable that can only have one value!

But by combining literals into **unions**, you can express a much more useful concept - for example, functions that only accept a certain set of known values:

```typescript
function printText(s: string, alignment: "left" | "right" | "center") {
  // ...
}
printText("Hello, world", "left");
printText("G'day, mate", "centre");
Argument of type '"centre"' is not assignable to parameter of type '"left" | "right" | "center"'.
```

# Utility Types
TypeScript has a set of utility types that are available for use out of the box.

### Partial
One of the most commonly used utility types is `Partial`.

The `Partial` utility type constructs a type with all properties of the given type set to optional.

**Example:**
```typescript
type User = {
    id: number
    username: string
    role: "member" | "contributor" | "admin"
}
```
```diff
+ type UpdatedUser = Partial<User>
```
```typescript
let nextUserId = 1

const users: User[] = [
    { id: nextUserId++, username: "john_doe", role: "member" },
    { id: nextUserId++, username: "jane_smith", role: "contributor" }
];

function updateUser(id: number, updates: UpdatedUser) {
    const foundUser = users.find(user => user.id === id)
    if (!foundUser) {
        console.error("User not found!")
        return
    }
    Object.assign(foundUser, updates)
}
```

### Omit
Another commonly used utility type is `Omit`.

`Omit` takes in a **type** AND a **string (or union of strings)**
property name(s), and returns a new type with those
properties removed.

**Example:**
```typescript
type User = {
    id: number
    username: string
    role: "member" | "contributor" | "admin"
}

let nextUserId = 1

const users: User[] = [
    { id: nextUserId++, username: "john_doe", role: "member" },
    { id: nextUserId++, username: "jane_smith", role: "contributor" }
];

```
```diff
- function addNewUser(newUser: Partial<User>): User 
+    function addNewUser(newUser: Omit<User, "id">): User {
        const user: User = {
            id: nextUserId++,
            ...newUser
        }
        users.push(user)
        return user
    }
```

# Any
The `any` type basically turns off TypeScript’s type checking for a variable.

> [!WARNING]
> Using `any` should be avoided as much as possible as it defeats the purpose of using TypeScript.

# [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html#handbook-content)
Generics are a way to make components work with any data type and not restrict them to one data type.

[Generics make it possible to design classes and methods that defer the specification of one or more type parameters until you use the class or method in your code.](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics)

**Example:**
```typescript
function identity<Type>(arg: Type): Type {
  return arg;
}
```