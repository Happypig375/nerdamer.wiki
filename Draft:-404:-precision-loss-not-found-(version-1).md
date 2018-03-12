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

## 3. Separation of non-mutating and mutating operations
i.e. Use non-mutating operations where possible; only use mutating operations where intermediate results are ignored or in performance-tight loops.

I propose the following in the Parser:
a. Rename existing functions `add`, `subtract`, `multiply`, `divide`, `pow` and `expand` to `mutatingAdd`, `mutatingSubtract`, `mutatingMultiply`, `mutatingDivide`, `mutatingPow` and `mutatingExpand`.
b. Investigate each line where these functions are used and determine if the mutating operations are really needed. If so, change them to use `mutatingAdd` etc.
c. Insert new non-mutating functions, e.g.
```js
add: function(a, b) {
    return _.mutatingAdd(a.clone(), b.clone());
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
            return _.mutatingMultiply(a.clone(), b.clone());
        };
```
```diff
        this.mutatingMultiply = function(a, b) { 
+           if (a instanceof BigDecimal && b instanceof BigDecimal) {
+               a.mantissa = a.mantissa.multiply(b.mantissa);
+               a.exponent = a.exponent.multiply(b.exponent));
+               return a;
+           }
            ...
        }
```
BigDecimal *op* Symbol would also need to be implemented.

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
BigDecimal.areCloseEnough = function(n1, n2, p /*precision*/) {
    var a = n1.clone(), b = n2.clone();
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
BigDecimal.isNegligible = function(n, ref, p /*precision*/, safety) {
    if(p < 0 && +ref) { //significant figures
        BigDecimal.scaleToExponent(n, ref.exponent.add(p - safety));
    } else { //decimal places
        BigDecimal.scaleToExponent(n, p + safety);
    }
    return n.mantissa.equals(0);
};
```

#### Alternative 1
Define all methods on Symbol as mutating and all methods on Parser as non-mutating.
After restructuring, `a.add(b)` would mutate a and `_.add(a, b)` would return a new Symbol for Symbols a and b.

#### Alternative 2
Like Alternative 1 but the other way around. `a.add(b)` would return a new Symbol while `_.add(a, b)` would mutate a.

#### Maybe Frac should reuse Parser operations too.

## 6. Constructing via infinite series or infinite products
BigDecimals should be able to be constructed from an infinite series or an infinite product.

```js
/**
 * Creates a BigDecimal from an infinite series.
 * 
 * @param {Symbol} generalTiteSeries = function(generalTerm, variable, i, p) {
    i = i || bigInt.zero;
    var current, decimal = new BigDecimal(bigInt.zero, bigInt.zero);
    while(!BigDecimal.isNegligible(current, decimal, p, 3)) {
        //store previous state
        prev = decimal;
        
        //add current term
        _.mutatingAdd(decimal, current = generalTerm.sub(variable, Symbol.integer(i)));
        
        //advance index by one
        i = i.next();
    }
}

/**
 * Creates a BigDecimal from an infinite product.
 * 
 * @param {Symbol} generalTerm - The general term to be substituted
 * @param {Symbol} variable - The variable to be substituted with the index of each term
 * @param {bigInt} i - The lower bound of the infinite product, defaults to 1
 * @param {Number} p - Precision of resulting BigDecimal,
 * interpreted as significant figures if negative and decimal places otherwise
 * @returns {BigDecimal}
 */
BigDecimal.fromInfiniteProduct = function(generalTerm, variable, i, p) {
    i = i || bigInt.one;
    var current, decimal = new BigDecimal(bigInt.one, bigInt.zero);
    while(!BigDecimal.isNegligible(current, decimal, p, 6) || !BigDecimal.isNegligible(_.mutatingSubtract(current, 1), decimal, p, 6)) {
        //store previous state
        prev = decimal;
        
        //multiply current term
        _.mutatingMultiply(decimal, current = generalTerm.sub(variable, Symbol.integer(i)));
        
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

By the way, all calls like `_.parse('1')` or `new Symbol(1)` should be replaced with `Symbol.integer(1)`.

## 7. Optimizations for constants
For constants like pi and e, I suggest a BigDecimalGenerator structure:
```js
function BigDecimalGenerator(accumulated, preciseTo, generalTerm, variable, i) {
    function err() {
        throw new Error('Constructor was called directly!');
    }
    if(!this instanceof BigDecimalGenerator) err();

    this.accumulated = accumulated;
    this.preciseTo = preciseTo;
    this.generalTerm = generalTerm;
    this.variable = variable;
    this.i = i;
    this.generate = err;
}

/**
 * Creates a BigDecimal from an infinite series.
 * 
 * @param {Frac} accumulated - The current accumulated value of the infinite series
 * @param {Number} preciseTo - The number of decimals that this number is accurate to
 * @param {Symbol} generalTerm - The general term to be substituted
 * @param {Symbol} variable - The variable to be substituted with the index of each term
 * @param {bigInt} i - The lower bound of the infinite product, defaults to 1
 * interpreted as significant figures if negative and decimal places otherwise
 * @returns {BigDecimal}
 */
BigDecimalGenerator.fromInfiniteSeries = function(accumulated, preciseTo, generalTerm, variable, i) {
    var g = new BigDecimalGenerator(accumulated, preciseTo, generalTerm, variable, i);
    g.generate = function(precision) {
        if(this.preciseTo > precision) return _.mutableDivide(BigDecimal.integer(accumulated.num), BigDecimal.integer(accumulated.den))
    };
    return g;
}

## 8. Using infinite series and infinite products
For functions that cannot return finite decimals, infinite series or infinite products should be used to provide decimal values when PARSE2NUMBER or evaluate is called.

For example:
```diff
        this.mutatingPow = function(a, b) { 
                ...
                if(aIsConstant && bIsConstant && a.equals(0) && b.lessThan(0))
                    throw new UndefinedError('Division by zero is not allowed!');
                
+               if(Settings.PARSE2NUMBER && a.equals('e') /*Yes, I know this condition is impossible*/) {
+                   return BigDecimal.fromInfiniteSeries(_.parse('x^n/n!').sub(new Symbol('x'), b), new Symbol('n'));
+               }
                
                //compute imaginary numbers right away
                if(Settings.PARSE2NUMBER && aIsConstant && bIsConstant && a.sign() < 0 && evenFraction(b)) { 
                ...
        };
```
Maybe the Parser should special-case e^*something* and call exp to speed up calculations.

## 9. Initial functions to implement

## 10. Exposing the API to Expression

## 11. LaTeX representation

## 12. External math functions but with arbitrary precision

## 13. Interoperability with buildFunction

## 14. Related issues