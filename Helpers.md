### [`typetags`]() Helpers

- [`getTag`](https://github.com/moatorres/typetags/wiki/helpers#getTag-%EF%B8%8F)
- [`hasToStringMethod`](https://github.com/moatorres/typetags/wiki/helpers#hasToStringMethod-%EF%B8%8F)
- [`hasDefaultTag`](https://github.com/moatorres/typetags/wiki/helpers#hasDefaultTag-%EF%B8%8F)

### `getTag` ⚡️ 
##### `Any → String | Any`

The `getTag` function can be used to retrieve an object's typetag. Behind the curtains, all it does is to call `Object.prototype.toString` over any value and return the result.

```js
const { getTag } = require('typetags')

const o = { foo: 'bar' }

const tag = getTag(o)

console.log(tag) // → '[object Object]'
```

### `hasToStringMethod` ⚡️
##### `Any → String | Any`

The `hasToStringMehtod` helper checks if _value_ has a valid `toString` method. To be considered a valid method, `value.toString` must be `typeof === 'function'`, otherwise returns `false`.

```js
import { hasToStringMethod } from 'typetags'

let nop = Object.create(null)
let yep = Object.create({})

console.log(hasToStringMethod(nop)) // → false
console.log(hasToStringMethod(yep)) // → true
```

### `hasDefaultTag` ⚡️
##### `Any → String | Any`

The `hasDefaultTag` helper allow us to check if _value_ has a native default tag. If the result of calling `getTag(value)` is not one of the default `TypeTags` value, returns `false`.

```js
import { hasDefaultTag } from 'typetags'

function User(name) {
  this.name = name
}

User.prototype.toString = function () {
  return `${this.name}`
}

const jack = new User('Jack')

console.log(hasDefaultTag(jack)) // → false
console.log(hasDefaultTag([1, 2, 3])) // → true
```