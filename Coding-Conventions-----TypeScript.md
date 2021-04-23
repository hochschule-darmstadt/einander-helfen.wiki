# TypeScript

## Functions
### Complexity
### 
### Documentation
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
simonSays(string: text): string {
    return "Simon says " + text;
}
```