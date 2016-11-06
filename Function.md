# Methods Defined Here

* [`<T>::partial(...any)`](#partial)

## [`partial`](../../blob/master/src/function/partial.js)

Returns a version of the function that has given parameters prefilled and passes given parameters through to the original, denoted by placeholders.

### Parameters

```javascript
this::partial(staticParams)
```

* `this`: {T}
* `...staticParams`: (any) The prefilled parameters.

### Example Usage

#### Unary `parseInt`

```javascript
parseInt::partial(_)("10", 2) // 10
```

#### Hexadecimal `parseInt`

```javascript
parseInt::partial(_, 16)("10") // 16
```

#### Fill Only the Second Argument

```javascript
function foo (a, b, c, d) {
  console.log(a, b, c, d);
}

foo::partial(_, 2, ___)(1, 3, 4) // logs "1 2 3 4"
```

#### Fill Only the Second Last Argument

```javascript
function foo (a, b, c, d) {
  console.log(a, b, c, d);
}

foo::partial(___, 3, _)(1, 2, 4) // logs "1 2 3 4"
```

#### Compose a Prototype Method

```javascript
const slice1 = Array.prototype.slice::partial(1, ___);
[1, 2, 3, 4]::slice1() // [2, 3, 4]
```