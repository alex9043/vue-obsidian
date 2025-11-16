# template
Сюда записывается основной HTML код с элементами vue, для динамического изменения структуры и контента страницы.
```js
<template>
  <div>{{ 5 }}</div>
  <div>{{ 5 / 2 }}</div>
  <div>{{ 10 + 1 }}</div>
</template>
```
![[Pasted image 20251116132303.png]]
В блоки кода, при помощи mustache синтаксиса можно записывать значения или простейшие JS операции.
## Script setup
```js
<script setup>
const a = 10
let b = 'Привет'
let x = true
let d = {
  a: 1,
}
let e = "<a href='/'>link</a>"
</script>

<template>
  <header>{{ a }}</header>
  <main>{{ b }}</main>
  <div>{{ c }}</div>
  <div>{{ x }}</div>
  <div v-html="e"></div>
  <footer>{{ d.a }}</footer>
</template>
```
В script setup можно хранить данные, обрабатывать их и брать их в template
![[Pasted image 20251116132543.png]]
