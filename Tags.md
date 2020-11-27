## Style
```html
<style [scope="module|create"] [as="components"]></style>
```
The default scope is `create`.
All classes, animations and components will be exported on module scoped style.

## Script
```html
<script [scope="module|create|render"]></script>
```
`props` and `children` are only available in render scoped script.

## Component
```html
<component name="Name" [scope="module|create"]></component>
```
Module scoped components will be exported.