# Methods Defined Here

* [`boolean::and(boolean)`](#and)
* [`boolean::not()`](#not)
* [`boolean::or(boolean)`](#or)
* [`boolean::xor(boolean)`](#xor)

## [`and`](../../blob/master/src/boolean/and.js)

Returns true if both operands are true.

### Parameters

```javascript
this::and(right)
```

* `this`: (boolean) Left boolean operand.
* `right`: (boolean) Right boolean operand.

### Basic Usage

```javascript
true::and(true) // true
true::and(false) // false
false::and(true) // false
false::and(false) // false
```

## [`not`](../../blob/master/src/boolean/not.js)

Returns the negation of the boolean.

### Parameters

```javascript
this::not()
```
* `this` (boolean) The boolean to negate.

### Basic Usage

```javascript
true::not() // false
false::not() // true
```

## [`or`](../../trine/blob/master/src/boolean/or.js)

Returns true if either of the operands is true.

### Parameters

```javascript
this::or(right)
```

* `this`: (boolean) Left boolean operand.
* `right`: (boolean) Right boolean operand.

### Basic Usage

```javascript
true::or(true) // true
true::or(false) // true
false::or(true) // true
false::or(false) // false
```

## [`xor`](../../blob/master/src/boolean/xor.js)

Returns true if one and only one of the conditions is true.

### Parameters

```javascript
this::xor(right)
```

* `this`: (boolean) Left boolean operand.
* `right`: (boolean) Right boolean operand.

### Basic Usage

```javascript
true::xor(true) // false
true::xor(false) // true
false::xor(true) // true
false::xor(false) // false
```