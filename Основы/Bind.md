# v-bind
```js
<script setup>
const a = 10
let b = 'Привет'
let x = true
let d = {
  a: 1,
}
let e = "<a href='/'>link</a>"
const color = 'red'
</script>

<template>
  <header>{{ a }}</header>
  <main>{{ b }}</main>
  <div>{{ c }}</div>
  <div v-bind:class="color">{{ x }}</div>
  <div v-html="e"></div>
  <footer>{{ d.a }}</footer>
</template>

<style scoped>
.red {
  color: red;
}
</style>
```
При помощи директивы v-bind можно назначать различные атрибуты в html, например класс
`v-bind:class="color` берет значение из script setup `const color = 'red'` и применяет css свойство из style `.red {color: red;}`
![[Pasted image 20251116133400.png]]
## Сокращенная форма
v-bind с атрибутами можно опускать и писать сокращенную форму
- :class
- :id
```js
<script setup>
const a = 10
let b = 'Привет'
let x = true
let d = {
  a: 1,
}
let e = "<a href='/'>link</a>"
const color = 'red'
</script>

<template>
  <header>{{ a }}</header>
  <main>{{ b }}</main>
  <div>{{ c }}</div>
  <div :class="color">{{ x }}</div>
  <div :id="color">{{ x }}</div>
  <div v-html="e"></div>
  <footer>{{ d.a }}</footer>
</template>

<style scoped>
.red {
  color: red;
}
</style>
```