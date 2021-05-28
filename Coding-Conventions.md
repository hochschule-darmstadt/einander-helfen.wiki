- [Language](#language)
- [Naming Conventions](#naming-conventions)
  * [1. Camel case](#1-camel-case)
  * [2. Self-explanatory](#2-self-explanatory)
  * [3. Minimalist](#3-minimalist)
- [Documentation](#documentation)

# Language
The working language of this project is english. Make sure to only use english comments, variable names, function names etc.

# Naming Conventions
*(For backend naming conventions, refer to the [Python subpage](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Python) instead.)*

The choice of the names of classes, components, variables, IDs, CSS classes etc. must conform to the following rules:

## 1. Camel case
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
## 2. Self-explanatory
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
## 3. Minimalist
Avoid redundancies or unnecessary extensions that are obvious or don't add any meaning.

**Bad**
```ts
class TheFriendlyConversationClass{
   simonSays(simonsText: string): string {}
   annaAnswers(annasAnswer: string): string {}
}
```
```CSS
.theFormatOfTheSpeech{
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

# Documentation
A self-explanatory code with a low complexity is able to reduce the amount of comments that are needed to explain the code. In some cases it's not possible to avoid complex codes. Use comments to describe difficult matters and to increase readability.

Never create a Pull Request with TODOs in the code! Take care of your TODO before creating a Pull Request or create a new issue and delete the comment from the code.

Further information about documentation can be found in the subsections of this page.