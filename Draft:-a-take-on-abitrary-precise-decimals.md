## 1. Objectives
- Configurable precision
- As little precision loss as possible (No 2.999999999999999555910790149937581045774 etc.)
- No ambiguity of values (sqrt(2) is not 131836323/93222358)
- No noticeable performance drops
- No clone() spam
- Little breaking changes
- Compatibility with buildFunction
- Beautiful LaTeX

## 2. Separation of immutable and mutable operations
i.e. Use immutable operations where possible; only use mutable operations where intermediate results are ignored or in performance-tight loops.

I propose the following in the Parser:
a. Rename existing functions `add`, `subtract`, `multiply`, `divide`, `pow` and `expand` to `mutableAdd`, `mutableSubtract`, `mutableMultiply`, `mutableDivide`, `mutablePow` and `mutableExpand`.
b. Investigate each line where these functions are used and determine if the mutable operations are really needed. If so, change them to use `mutableAdd` etc.
c. Insert new immutable functions, e.g.
```js
add: function(a, b) {
    return _.mutableAdd(a.clone(), b.clone());
}
```

## 3. The BigDecimal structure
```js
function BigDecimal(mantissa, exponent) {
    if(!this instanceof BigDecimal) return new BigDecimal(mantissa, exponent);
    this.mantissa = mantissa;
    this.exponent = exponent;
}
```
This is the classical structure of every real number data type out there. The mantissa and the exponent store bigInts to achieve arbitrary precision.

## 4. Reusing Parser operations
Currently the Parser operations support Symbols, Vectors and Matrices. I propose that 