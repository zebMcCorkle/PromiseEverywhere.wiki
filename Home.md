PromiseEverywhere is a Promise expansion library that aims to make Promises the only kind of object you will ever need to pass around in ES6 (or even ES5/3 if you have an external Promises/A+ library).

# To-do List

 - [ ] Work with CommonJS
 - [ ] Accept rejections properly
 - [ ] Use generators and `yield` to allow async programming to look a little more synchronous

# Function reference

## `Constant` - `function Constant(value) returns Promise`
Creates a Promise that immediately resolves to `value`
### Examples
```js
add(Constant(1), Constant(2)).then(function(val) {
  assert(val, 3)
})
```

## `Promisify` - `function Promisify(functionToCall, ...args) returns Promise`
Calls a function and returns a resolved promise with the return value of the function
### Examples
```js
add(Promisify(addSync, 1, 1), Constant(2)).then(function(val) {
  assert(val, 4)
})
```

## `PromiseAcceptor` - `function PromiseAcceptor(functionToConvert) returns Function`
Converts a function that takes literal values as arguments to taking Promises as arguments and being called when all Promises are resolved
### Examples
```js
function add(p1, p2) {
  return Number(p1) + Number(p2)
}
add = PromiseAcceptor(add)
// Directly from pe.js!
```

## `cbToPromise` - `function cbToPromise(functionToConvert) returns Function`
Converts a legacy function that takes a callback to returning a Promise
### Examples
```js
// Node.js
var fs = require('fs')
var readFile = cbToPromise(fs.readFile)

readFile('hi.txt').then(function(args) {
  // args is [err, data]
  var err = args[0]
  var data = args[1]
  
  if (err) return
  console.log(data)
})
```

## `add` - `function add(first, second) returns Promise`
Example PromiseEverywhere function that adds two (Promise) Numbers and returns a (Promise that resolves to a) Number.
### Examples
```js
add(Constant(1), Constant(1)).then(function(result) {
  assert(result, 2)
})
```
