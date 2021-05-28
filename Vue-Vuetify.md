- [Components](#components)
- [Styling conventions](#styling-conventions)

# Components
Comment each component at the top of the file. Give a precise description of what the component contains, what it does and where it can be found on the website.

# Styling conventions
All style information should be in the style segment of the file.
If possible use dynamic values like `margin: 50%` instead of `margin: 100px`.

**Bad**
```html
<v-btn style="background: #00254f0c; width: 80%"/>
```
**Good**
```html
<v-btn class="button"/>
...
<style>
.button {
   background: #00254f0c;
   width: 80%;
}
</style>
```