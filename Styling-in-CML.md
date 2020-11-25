# Styling in CML

- CML replaces all class names in `style` tags with unique class names.
  (e.g. `.bold` to `.c0`)
- CML replaces all animation names in `style` tags with unique animation names.
  (e.g. `@keyframes fadeIn` to `@keyframes a0`)
- CML replaces all class names in `class` attributes with their corresponding unique class names.
  (e.g. `<p class="bold">` to `<p class="c0">`
- CML replaces all animation names in `style` tags and `style` attributes with their corresponding unique names.
  (e.g. `animation: fadeIn 1s` to `animation: a0 1s`)
- CML replaces all `url()` in `style` tags and `style` attributes with their resolved path.
- CML omits `link` tags.
- CML provides `classes` object to retrieve unique class name by their class name and `animations` object to retrieve unique animation name by their animation name.

```html
<style>
  .bold { font-weight: bold }

  @keyframes fadeIn {
    from { opacity: 0 }
    to { opacity: 1 }
  }
</style>

<script>
  console.log(classes)    // { bold: 'c0' }
  console.log(animations) // { fadeIn: 'k0' }
</script>

<p class="bold" style="animation: fadeIn 1s">Hello world!</p>
```

## Style as Components

CML also provides style as components to define global internal components from given CSS.

```html
<style as="components">
  .Red {
    color: red;
  }
  p.Blue { /* use `p` instead of `div` */
    color: blue;
  }
</style>

<Red>Hello world!</Red>
<Green>Hello world!</Green>
```
