# General

## Language
The working language of this project is englisch. Make sure to only use english comments, variable names, function names etc.

## Naming Conventions
The choice of the names of classes, components, variables, IDs, CSS classes etc. must conform to the following rules:

### 1. Camel case
Use the camel case format, starting with a lowercase letter. 

**Special cases:**
1. Classes and components have to start with a captial letter.
2. CSS Classes that only apply to the mobile view have to get the suffix "_mobile"

**Bad**
```ts
class friendly_conversation {
   simonsays(text: string): string {}
   anna_Answers(reponse: string): string {}
}
```
```CSS
.speech_format{
   font-size: large;
}
.SpeechFormatMobile{
   font-size: small;
}
```
**Good**
```ts
class FriendlyConversation {
   simonSays(text: string): string {}
   annaAnswers(reponse: string): string {}
}
```
```CSS
.speechFormat{
   font-size: large;
   font-family: Comic Sans;
}
.speechFormat_mobile {
   font-size: small;
   font-family: Comic Sans;
}
```
### 2. Self-explanatory
Choose a name that is self-explanatory so you immediately know what it stands for.

**Bad**
```ts
class SuperCoolClass{
   a(b: string): string {}
   c(d: string): string {}
}
```
```CSS
.abcd{
   font-size: small;
   font-family: Comic Sans;
}
```
**Good**
```ts
class FriendlyConversation {
   simonSays(text: string): string {}
   annaAnswers(reponse: string): string {}
}
```
```CSS
.speechFormat{
   font-size: small;
   font-family: Comic Sans;
}
```

# TypeScript

## Functions

# Vue


# Styling conventions
All style information should be in the style segment of the file.
If possible use dynamic values like `margin: 50%` instead of `margin: 100px`.

# Documentation

## Functions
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
## Components
Comment each component at the top of the file. Give a precise description of what the component contains, what it does and where it can be found on the website.


  