## ES6 Features
http://es6-features.org/
https://habrahabr.ru/post/305900/

## Что мы не делаем
- мы НЕ пишем `require()` -> `import/export`
- мы НЕ пишем `var` -> `const/let`
- мы НЕ используем `Function Declaration` -> `Function Expression`
```
//Bad
function sayHi(hello) {
  alert(hello)
}

//Good
const sayHi = hello => alert(hello)
```
- мы НЕ ставим `;` -> babel ставит их сам
- мы НЕ пишем двойные ковычки `"` -> `'`
- мы НЕ используем `Object.assign` -> `{ ...object }`

- мы ИСПОЛЬЗУЕМ сокращенную запись свойства объекта
```
// плохо
const obj = {
  lukeSkywalker: lukeSkywalker
}

// хорошо
const obj = {
  lukeSkywalker
}
```

- мы ИСПОЛЬЗУЕМ и ЛЮБИМ деструктуризацию
```
// плохо
const one = data.one
const two = data.two

// хорошо
const { one = 0, two } = data
```
