# Methods Defined Here

* [`any::equals(any)`](#equals)
* [`any::is(any)`](#is)
* [`any::prop(string)`](#prop)
* [`<T>::toFunction()`](#toFunction)

## [`equals`](../../blob/master/src/value/equals.js)

Returns the strict equality of the two operands.

### Parameters

```javascript
this::equals(right)
```

* `this`: (any) The left operand to compare.
* `right`: (any) The right operand to compare to.

### Basic Usage

```javascript
"foo"::equals("bar") // false
"bar"::equals("bar") // true
```

## [`is`](../../blob/master/src/value/is.js)

Determine if the bound value is the same as the specified value.

### Parameters

```javascript
this::is(value)
```

* `this`: (any)
* `value`: (any) The value to compare the bound value to.

### Basic Usage

```javascript
"foo"::is("foo") // true
"foo"::is("bar") // false
```

## [`prop`](../../blob/master/src/value/prop.js)

Returns the value of the property by given key.

### Parameters

```javascript
this::prop(key)
```

* `this`: (any)
* `key`: (string)

### Basic Usage

```javascript
[1,2,3]::prop("length") // 3
```

## [`toFunction`](../../blob/master/src/value/toFunction.js)

Returns a function that always returns the given value.

### Parameters

```javascript
this::toFunction()
```

* `this`: (T) The value the function should return.

### Basic Usage

```javascript
let fn = 1::toFunction();
fn() // returns 1
fn() // returns 1
```