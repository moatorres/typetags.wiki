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

#### Using `typetags` to detect object class

Every object has a `toString()` method that is automatically called when the object is to be represented as a text value or when an object is referred to in a manner in which a string is expected.

By default, the `toString()` method is inherited by every object descended from `Object`. If this method is not overridden in a custom object, `toString()` returns "`[object type]`", where `type` is the object type. The following code illustrates this:

```js
const o = new Object()
o.toString() // → [object Object]
```

<sup>See [Mozilla MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString#description)</sup>

Although using `toString()` in this way is unreliable, as **objects can change the behavior of `Object.prototype.toString()`** this library might be helpful when you need to compare objects' tags inside a procedure call or if you just need a quick reference.

```js
const { TypeTags, getTag } = require('typetags')

function isArray (value) {
  return typeof value === 'object' && getTag(value) === TypeTags.Array
}
```