# Node.js Object [TypeTags](https://github.com/moatorres/typetags)

### String representations of object in Node.js

This package contains a list of default string representations of [objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference) in Node.js, as returned from `Object.prototype.toString.call(value)` — [see the full list here](https://github.com/moatorres/typetags/blob/master/lib/type-tags.js).

### 📦 [`typetags`](https://www.npmjs.com/package/typetags)

NPM

```sh
npm install typetags
```

Yarn

```sh
yarn add typetags
```

Check the reference [here](https://github.com/moatorres/typetags/wiki/api)

# Usage ⚡️

### [`Typetags`](https://github.com/moatorres/typetags/wiki/typetags)

The `TypeTags` object contains a list of strings, each representing an object type. You can use it to check if an object's typetag matches the default tag of its data type.

```js
import { TypeTags } from 'typetags'

const o = { foo: 'bar' }

if (o.toString() !== TypeTags.Object) {
  doSomething()
}
```

### [`Helpers`](https://github.com/moatorres/typetags/wiki/helpers)

The `getTag` function can be used to retrieve an object's typetag. Behind the curtains, all it does is to call `Object.prototype.toString` over any value and return the result.

```js
const { getTag } = require('typetags')

const o = { foo: 'bar' }

const tag = getTag(o)

console.log(tag) // → '[object Object]'
```

### [`Predicates`](https://github.com/moatorres/typetags/wiki/predicates)

There are two kinds of `Predicates` to help us with assertions: generics and specifics. 

#### Generics

Used for overall checks. For example, to check if an object has a valid `toString` method:

```js
const { hasToStringMethod } = require('typetags')

const o = Object.create(null)

hasToStringMethod(o) // → false
```

#### Specifics
  
Allow us to check for specific tags:

```js
const { isArrayTag, getTag } = require('typetags')

const arr = [1, 2, 3]
const tag = arr.toString() // → 1,2,3

isArrayTag(tag) // → false

// however
console.log(getTag(arr)) // → '[object Array]'
```

Check [this page](https://github.com/moatorres/typetags/wiki/predicates) for a reference list of all predicates

---

## Using `typetags` to detect object class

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

#### Bundles

`esm`

```js
import { isDefaultTag } from 'typetags'
```

`cjs`

```js
const { isDefaultTag } = require('typetags')
```

`umd`

```html
<script src="dist/umd/typetags.min.js"></script>
```