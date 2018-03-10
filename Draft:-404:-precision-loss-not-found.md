## 1. Problem
Nerdamer uses native JavaScript Numbers which restricts Nerdamer's ability to achieve a high decimal precision. This proposal attempts to solve that using a BigDecimal data type which can store arbitrary precise decimals.

## 2. Objectives
- Configurable precision
- As little precision loss as possible (No 2.999999999999999555910790149937581045774 etc.)
- No ambiguity of values (sqrt(2) is not 131836323/93222358)
- No noticeable performance drops
- No clone() spam
- Little breaking changes
- Compatibility with buildFunction
- Beautiful LaTeX

## 3. Separation of immutable and mutable operations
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

## 4. The BigDecimal structure
```js
function BigDecimal(mantissa, exponent) {
    if(!this instanceof BigDecimal) return new BigDecimal(mantissa, exponent);
    this.mantissa = bigInt(mantissa);
    this.exponent = bigInt(exponent);
}
```
This is the classical structure of every real number data type out there. The mantissa and the exponent store bigInts to achieve arbitrary precision.

## 5. Reusing Parser operations
Currently the Parser operations support Symbols, Vectors and Matrices. I propose that BigDecimals should also be supported.

For example:
```diff
        this.multiply = function(a, b) { 
+           if (a instanceof BigDecimal && b instanceof BigDecimal) {
+               return new BigDecimal(a.mantissa.multiply(b.mantissa), a.exponent.multiply(b.exponent));
+           }
            return _.mutableMultiply(a.clone(), b.clone());
        };
```
```diff
        this.mutableMultiply = function(a, b) { 
+           if (a instanceof BigDecimal && b instanceof BigDecimal) {
+               a.mantissa = a.mantissa.multiply(b.mantissa);
+               a.exponent = a.exponent.multiply(b.exponent));
+               return a;
+           }
            ...
        }
```

Here are some functions to help out inside the Parser's implementation:
```js
//For reuse in Parser methods
BigDecimal.prototype.clone = function() { return new BigDecimal(this.mantissa, this.exponent); };

BigDecimal.scaleExponent = function(n, scale) {
    if(scale > 0) {
        n.exponent = n.exponent.add(scale);
        var tenToScale = bigInt[10].pow(scale);
        var divmod = n.mantissa.divmod(tenToScale);
        //round 0.5~1 to 1
        n.mantissa = divmod.quotient.add(divmod.remainder.compareAbs(tenToScale.divide(2)) === -1 ? 0 : 1);
    } else {
        n.exponent = n.exponent.add(scale);
        n.mantissa = n.mantissa.multiply(bigInt[10].pow(bigInt(scale).negate()));
    }
};
BigDecimal.scaleToExponent = function(n, exponent) { BigDecimal.scaleExponent(n, n.exponent.subtract(exponent).negate()); };

//aka get mantissa length
BigDecimal.getSigFigs = function(n) {
    //Directly working with the fields of bigInts
    var valueLength = n.mantissa.value.length, length = 0;
    for(var i = 0; i < valueLength - 1; i++) length += 7;
    length += (n.mantissa.value[i] || n.mantissa.value).toString().length;
    return length;
};
//aka set mantissa length
BigDecimal.setSigFigs = function(n, figures) { BigDecimal.scaleExponent(n, BigDecimal.getSigFigs(n) - figures); };

//To be called at the end of all BigDecimal operations (add, subtract etc)
BigDecimal.simplify = function(n) {
    if(n.mantissa.equals(0)) {
        n.exponent = bigInt.zero;
    } else {
        var zeroes = /0+$/.exec(n.mantissa.toString())[0];
        if(!zeroes) return;
        BigDecimal.scaleExponent(n, zeroes.length);
    }
};

//For add and subtract
BigDecimal.equateExponents = function(a, b) {
    if(a.exponent.lt(b.exponent)) BigDecimal.scaleToExponent(b, a.exponent);
    else BigDecimal.scaleToExponent(a, b.exponent);
};

//Equality and comparison
BigDecimal.areCloseEnough = function(n1, n2) {
    var a = n1.clone(), b = n2.clone(), p = Settings.PRECISION;
    if(p < 0) { //significant figures
        BigDecimal.setSigFigs(a, -p);
        BigDecimal.setSigFigs(b, -p);
    } else { //decimal places
        BigDecimal.scaleToExponent(a, p);
        BigDecimal.scaleToExponent(b, p);
    }
    return a.equals(b);
};

{
    var comparison = ['eq', 'equals', 'neq', 'gt', 'lt', 'geq', 'leq'];
    for(x in comparison)
        BigDecimal.prototype[comparison[x]] = function(n) { return this.mantissa[comparison[x]](n.mantissa) && this.exponent[comparison[x]](n.exponent); };
}

//For the following...
BigDecimal.isNegligible = function(n, ref) {
    var p = Settings.PRECISION;
    if(p < 0 && +ref) { //significant figures
        BigDecimal.scaleToExponent(n, ref.exponent + p);
    } else { //decimal places
        BigDecimal.scaleToExponent(n, p);
    }
    return n.mantissa.equals(0);
};
```

#### Alternative 1
Define all methods on Symbol as mutable and all methods on Parser as immutable.
After restructuring, `a.add(b)` would mutate a and `_.add(a, b)` would return a new Symbol for Symbols a and b.

#### Alternative 2
Like Alternative 1 but the other way around. `a.add(b)` would return a new Symbol while `_.add(a, b)` would mutate a.

#### Maybe Frac should reuse Parser operations too.

## 6. Constructing via infinite series
BigDecimals should be able to be constructed from an infinite series.

```js
/**
 * This is the method that triggers the parsing of the string. It generates a parse tree but processes 
 * 
 * @param {Symbol} generalTerm - The general term to be substituted
 * @param {Symbol} variable - The variable to be substituted with the index of each term
 * @param {bigInt} i - The lower bound of the infinite series
 * @returns {BigDecimal}
 */
BigDecimal.fromInfiniteSeries = function(generalTerm, variable, i) {
    i = i || bigInt.zero;
    var current, decimal = new BigDecimal(bigInt.zero, bigInt.zero);
    while(!BigDecimal.isNegligible(current, decimal)) {
        //store previous state
        prev = decimal;
        
        //add current term
        _.mutableAdd(decimal, current = generalTerm.sub(variable, Symbol.integer(i)));
        
        //advance index by one
        i = i.next();
    }
}
```
```js
BigDecimal.integer = function(int) { return new BigDecimal(bigInt(int), bigInt.zero); };
```
```js
    Symbol.integer = function(int) {
        this.group = N;
        this.value = CONST_HASH; 
        this.multiplier = Frac.integer(int);
    };
```
```js
    Frac.integer = function(int) {
        this.num = bigInt(int);
        this.den = bigInt.one;
    };
```

By the way, all calls like `_.parse("1")` or `new Symbol(1)` should be replaced with `Symbol.integer(1)`.

## 7. Using infinite series
For functions that cannot return finite decimals, infinite series should be used to provide decimal values when PARSE2NUMBER or evaluate is called.