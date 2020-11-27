## Substitution

Syntax: `{{expression}}`

## Child Substitution
```html
<script>
  let name = 'John'
</script>

<p>Hello {{name}}!</p>
```

## Attribute Substitution
```html
<script>
  let color = 'red'
</script>

<p style="color: {{color}}">Hello world!</p>
```

## Boolean Attribute Substitution
```html
<script>
  let checked = true
</script>

<input type="checkbox" checked="{{checked}}"/>
```

## Event
```html
<button onclick="alert('Hello world!')">Click Here</button>
```

## Listener Reference
```html
<script>
  function showMessage () {
    alert('Hello world!')
  }
</script>

<button onclick="showMessage"></button>
```

## If

Syntax: `if="expression"`

```html
<script>
  let number = 1
</script>
<p if="number % 2 === 0">Even</p>
<p if="number % 2 === 1">Odd</p>
```

## Each
Syntax: `each="value[, key] in expression"`
```html
<script>
  let numbers = [1, 2, 3]
</script>

<ul>
  <li each="number in numbers">
    {{number}}
  </li>
</li>
```

## Component
```html
<component name="Message">
  <p style="color: {{props.color}}">
    {{children}}
  </p>
</component>

<Message color="red">Hello world!</Message>
```
