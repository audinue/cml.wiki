All component name should start with an upper case letter.

## Default Component
```html
<!-- hello.cml -->
Hello world!
```
```html
<!-- app.cml -->
<script scope="module">
  import Hello from './hello.cml'
</script>

<Hello/>
```

## Internal Component
```html
<component name="Hello">
  Hello world!
</component>

<Hello/>
```

### Internal Component Scope
```html
<style>
  .red {
    color: red;
  }
</style>

<script>
  let name = 'John'
</script>

<component name="Hello">
  <p class="red">Hello {{name}}!</p>
</component>

<Hello/>
```

## Module Scoped Internal Component
```html
<!-- hello.cml -->
<script>
  let name = 'John'
</script>

<component name="Hello" scope="module">
  <!-- `name` is unavailable here -->
  Hello world!
</component>
```
```html
<!-- app.cml -->
<script scope="module">
  import { Hello } from './hello.cml'
</script>

<Hello/>
```