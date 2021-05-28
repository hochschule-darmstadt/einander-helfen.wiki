- [General Information](#general-information)
- [Classes](#classes)
  * [Complexity](#complexity)
  * [Documentation](#documentation)
- [Functions](#functions)
  * [Complexity](#complexity-1)
    + [1. Only one functionality](#1-only-one-functionality)
    + [2. Self-explanatory function names](#2-self-explanatory-function-names)
    + [3. No flags as function parameters](#3-no-flags-as-function-parameters)
    + [4. Encapsulate conditionals](#4-encapsulate-conditionals)
    + [5. Avoid negative contitionals](#5-avoid-negative-contitionals)
    + [6. Avoid redundant or dead code](#6-avoid-redundant-or-dead-code)
  * [Documentation](#documentation-1)
- [Objects and Data Structures](#objects-and-data-structures)
  * [Getters and setters](#getters-and-setters)
  * [Use private/protected](#use-private-protected)
  * [Ensure immutability](#ensure-immutability)
# General Information

Regarding the use of coding conventions, we suggest following this advice:

> A style guide is about consistency. Consistency with this style guide is important. Consistency within a project is more important. Consistency within one module or function is the most important.

> However, know when to be inconsistent -- sometimes style guide recommendations just aren't applicable. When in doubt, use your best judgment. Look at other examples and decide what looks best.

# Classes
## Complexity
To reduce the complexity of classes avoid monster classes that have hundreds of functionalities. A class should follow the _Single Responsibility principle_ with a small set of functionalities. Split classes to reduce the size.

## Documentation
Every class must have a doc comment that contains a small description about what the class is doing. Avoid unnecessary texts like "This class..." to keep a minimalist but sufficient documentation.

**Bad**
```ts
/**
* This class prints out a conversation between Simon and Anna.
*/
class FriendlyConversation {
   simonSays(text: string): string {}
   annaAnswers(reponse: string): string {}
}
```

**Good**
```ts
/**
* Prints out a conversation between Simon and Anna.
*/
class FriendlyConversation {
   simonSays(text: string): string {}
   annaAnswers(reponse: string): string {}
}
```

# Functions
## Complexity
To reduce the complexity of functions follow these rules:
### 1. Only one functionality
A function should only do one thing. If your function does multiple things you should isolate every functionality into a new function.

**Bad**
```ts
averageBodyHeight(heights: number[]): number {
   let heightSum = 0;
   for (height in heights) {
      heightSum += height;
   }
   return heightSum/heights.length;
} 
```

**Good**
```ts
averageBodyHeight(heights: number[]): number {
   let sum = sumHeights(heights);
   return sum/heights.length;
}
sumHeights(heights: number[]) number {
   let sum = 0;
   for (height in heights) {
      heightSum += height;
   }
   return sum;
}
```

### 2. Self-explanatory function names
Function names should say what they do.

**Bad**
```ts
abc(heights: number[]): number {...}
```

**Good**
```ts
averageBodyHeight(heights: number[]): number {...}
```

### 3. No flags as function parameters
Instead of using a flag to decide what the function shall do, create a new function for each functionality.

**Bad**
```ts
createFile(name: string, temp: boolean) {
   if (temp) {
     fs.create(`./temp/${name}`);
   } else {
     fs.create(name);
   }
}
```

**Good**
```ts
createTempFile(name: string) {
   createFile(`./temp/${name}`);
}

createFile(name: string) {
   fs.create(name);
}
```

### 4. Encapsulate conditionals
Create a new function to calculate conditionals instead of doing it directly.

**Bad**
```ts
buyEggs(eggsLeft: number, bakeCake: boolean): void {
   if(eggsLeft < 2 && workDay) {
      ...
   }
} 
```

**Good**
```ts
buyEggs(eggsLeft: number, bakeCake: boolean): void {
   if(eggsNeeded(eggsLeft, bakeCake) {
      ...
   }
} 

eggsNeeded(eggsLeft: number, bakeCake: boolean) {
   return eggsLeft < 2 && nakeCake;
}
```

### 5. Avoid negative contitionals
Conditional functions should always be positive. To get a negative condition use the logical NOT(!) operator.

**Bad**
```ts
buyEggs(eggsLeft: number, bakeCake: boolean): void {
   if(eggsNotNeeded(eggsLeft, bakeCake) {
      conolse.log("Eggs not needed");
   }
} 

eggsNotNeeded(eggsLeft: number, bakeCake: boolean) {
   return eggsLeft < 2 && bakeCake;
}
```

**Good**
```ts
buyEggs(eggsLeft: number, bakeCake: boolean): void {
   if(!eggsNeeded(eggsLeft, bakeCake) {
      conolse.log("Eggs not needed");
   }
} 

eggsNeeded(eggsLeft: number, bakeCake: boolean) {
   return eggsLeft < 2 && bakeCake;
}
```

### 6. Avoid redundant or dead code
If a functionality was replaced or is not needed anymore make sure to remove it from the code. 
Before adding a new function make sure there is not already a function doing it. 

## Documentation
Comment each function above its declaration with a description of what the function does, its parameters and its return value. Make a minimalist, but sufficient description without using redundant phrasing like e.g. "This function does..." etc.

The first line of the comment is the description of the whole function, next is the parameters with the type, name and short description of each parameter; a new line for each parameter. Also take notes on whether a parameter can be null and what happens if it is null, or if a parameter should not be null. Lastly put the return value with its type and a short description. 
If there are no parameters and/or return values, these points can be left out.
```ts
/** 
* Adds "Simon says" to the given text.
* 
* @param {string} text: This is the text you want to have "Simon says" added to. Should not be null.
* @return {string}: Given text starting with "Simon says".
**/
simonSays(text: string): string {
    return "Simon says " + text;
}
```
# Objects and Data Structures
## Getters and setters
To access and modify members of a class create getters and setters.

**Bad**

```ts
class BankAccount {
   private accountBalance: number = 0;

   logBalance() void {
      console.log(balance);
   }
}
```

**Good**
```ts
class BankAccount {
   private accountBalance: number = 0;

   get balance(): number {
     return this.accountBalance;
   }

   set balance(value: number) {
     this.accountBalance = value;
   }

   logBalance() void {
      console.log(balance);
   }
}
```

## Use private/protected
Members without a modifier get the default `public` and can be accessed from every part of the program. However if a member should only be accessible inside of the class use the `private` modifier. Use `protected` if derived classes should be able to access the member, too.

**Bad**
```ts
class Animal {
   name: string;
   constructor(theName: string) {
     this.name = theName;
   }
}
```
```ts
**Good**
class Animal {
   private name: string;
   constructor(theName: string) {
     this.name = theName;
   }
}
```

## Ensure immutability
If a class member should not be modified use `readonly` to make it immutable.

**Bad**
```ts
class Employee {
   empCode: number;
   empName: string;
   ...
}
```
**Good**
```ts
class Employee {
   readonly empCode: number;
   empName: string;
   ...
}
```