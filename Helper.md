### [`typetags`]() Helper

#### `getTag` ⚡️

The `getTag` function can be used to retrieve an object's typetag. Behind the curtains, all it does is to call `Object.prototype.toString` over any value and return the result.

```js
const { getTag } = require('typetags')

const o = { foo: 'bar' }

const tag = getTag(o)

console.log(tag) // → '[object Object]'
```

#### Any → String | Any