## Classes and Animations Object

```html
<style>
  .red {
    color: red;
    animation: fadeIn 1s;
  }
  .green {
    color: green;
  }
  @keyframes fadeIn {
    from { opacity: 0 }
    to { opacity: 1 }
  }
</style>

<p class="red">Hello world!</p>
<p class="{{classes.green}}" style="animation: {{animations.fadeIn}} 1s">Hello world!</p>
```

## CSS Declaration Expansion
```css
/* red.css */
.red {
  color: red;
}
```
```html
<style>
  .bold {
    font-weight: bold;
  }
  .message {
    expand: bold;
    expand: red from './red.css';
    text-align: center;
  }
</style>

<p class="message">Hello world!</p>
```

## Style as Components
```html
<style as="components">
  .Red {
    color: red;
  }
  p.Green { /* use <p> instead of <div> */
    color: green;
  }
</style>

<Red>Hello world!</Red>
<Green>Hello world!</Green>
```

## Scope
The default scope is `create`.
All classes, animations and components in `module` scoped style will be exported.

```html
<!-- red.cml -->
<style scope="module">
  .red {
    color: red;
  }
</style>
```
```html
<!-- app.cml -->
<script>
  import { classes } from './red.cml'
</script>

<p class="{{classes.red}}">Hello world!</p>
```