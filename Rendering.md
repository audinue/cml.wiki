# Rendering

## Child Subtitution
```html
<script>
  let name = 'John'
</script>
<p>Hello {{name}}!</p>
```

## Attribute Subtitution
```html
<script>
  let color = 'red'
</script>
<p style="color: {{color}}">Hello world!</p>
```

## Boolean Attribute Subtitution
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
  function showMessage (event) {
    console.assert(this.localName === 'button')
    alert('Hello world!')
  }
</script>
<button onclick="showMessage"></button>
```

## If
```html
<script>
  let number = 1
</script>
<p if="number % 2 === 0">Even</p>
<p if="number % 2 === 1">Odd</p>
```

## If Tag
```html
<script>
  let number = 1
</script>
<if query="number % 2 === 0">
  <p>Even</p>
</if>
<if query="number % 2 === 0">
  <p>Odd</p>
</if>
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

## Each Tag
```html
<script>
  let numbers = [1, 2, 3]
</script>
<each query="number in numbers">
  <p>{{number}}</p>
</each>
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
