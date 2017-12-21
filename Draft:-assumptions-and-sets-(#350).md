To: @jiggzson Merry Christmas!!!! 🎄🎅🎁☃️❄️
Here is my "gift" 🎁 for you. 😃
(Also 350th issue special)

Note: All syntax are temporary and can be changed anytime.
Note: [EXTENSION] means that it is an extension inside this proposal, not implementing is OK.

## 1. The problem
See this: sqrt(x^2) => abs(x)
But: sqrt(i^2) => i, while abs(i) => 1
So, sqrt(i^2) is not abs(i).

Does this mean that this simplification is invalid?
No, because this simplification is defined for real numbers, but I provided an imaginary number.

However, there is no differentiating between simplification of real variables and complex variables, so this happens. A way to differentiate between real and complex variables would be helpful in this situation.

## 2. Sets

### 2.1. Set notation
In Mathematics, sets are used to constrain the value of a variable.
I thought of a syntax which is currently unused and resembles sets.

Symbol|Syntax|Set|Values
-|-|-|-
𝔹|{B}|Boolean values|[0,1]
ℂ|{C}|Complex numbers|[1+i,i,5i-7/5,4/3-6/7i,Infinity+i...]
ℕ|{N}|Natural numbers|[0,1,2,3,4,5,6,7...]
∅|{}|Empty|[]
ℙ|{P}|Prime numbers|[2,3,5,7,11,13...]
ℚ|{Q}|Rational numbers|[1/3,-5/4,8/9,44/57,-188/97...]
ℝ|{R}|Real numbers|[pi,e,sqrt(2),3^(5/3)...]
𝕌|{U}|Universal|[3,-1,sqrt(-2),6/7,pi,4^(7/3),(-1-i)^(8/7)...]
ℤ|{Z}|Integers|[0,-1,5,87,-999,3847574987,-567586758...]

**Question**: Should {N} include 0? I included it in here, but excluding it is also OK.

**Question**: {U} doesn't really make sense as nerdamer only supports up to complex numbers. No quaternions, ordinals... So {U} can be ignored?

**Question**: Alternate syntax:
1. Literal characters B, C, N..., although accidental use would be possible
2. Literal words Boolean, Complex, Natural..., although the names are too long
Should we use the proposed syntax (preferred) or one of these two?

### 2.2. Set modifiers
The sets ℚ, ℝ, and ℤ can be used in conjunction with +, - or * to constrain the value even more.
\+ limits the values to positive values (excluding 0),
\- limits the values to negative values (excluding 0), and
\* limits the values to non-negative values (including 0).

For the set of natural numbers excluding zero, use ℤ+, which denote the set of positive integers.

Symbol|Syntax|Set|Values
-|-|-|-
ℚ⁺|{Q+}|Positive rationals|[7/3,5/7,56/67,444/445...]
ℝ⁻|{R-}|Negative reals|[-pi,-sqrt(56),-e^pi,-pi^e,-5^(6/7)...]
ℤ*|{Z*}|Non-negative integers|[0,6,11,888,77777,87425425824753486...]

**Question:** Given a set S, should we allow syntax:
a) {S+}
b) {+S}
c) {S+} and {+S}
? (no bias here)

### 2.3. The in statement (depends on #252 and #254)
To denote that a variable is in a set, the in statement is used.
For example:

Statement|In statement|Syntax
-|-|-
x is a prime number.|x∈ℙ|x in {P}
x is a negative real number.|x∈ℝ-|x in {R-}
x is a positive integer.|x∈ℤ+|x in {Z+}

If the specified value is known to be in the set or known not to be in the set, a value in {B} is returned, aka 0 or 1. For example, 1 in {N} will return 1, while -1 in {N} will return 0. This statement will not evaluate otherwise.

This statement can also be used with vectors. For example, x in [0,1,2,3] is a valid in statement constraining the value of x to either 0, 1, 2 or 3, while 7 in [4,3,2] will return 0.

**Question**: Given a set S, use syntax x in {S} (preferred) or in(x, {S})? The function version seems clumsy. (Imported from https://github.com/jiggzson/nerdamer/issues/252#issuecomment-345826693)

**Question**: The rules of returning a Boolean seems complicated. Maybe revise the Boolean representation to use true and false instead to increase clarity? (Also the values in {B} will change to [false, true] correspondingly.) (no bias here)

### 2.4. Coordinate spaces [EXTENSION]

A similar constraint can be applied to vectors using coordinate spaces.
For example:

Symbol|Syntax|Set|Examples
-|-|-|-
ℝ²|{R^2}|2-dimensional real coordinate space|[1,1.3],[4/3,6/7],[pi,1/pi]...
ℂ³|{C^3}|3-dimensional complex coordinate space|[i,6-i,6+i],[5-3i,7+2/3i,5/9-i/9000]...

**Question**: So, for x in {R}, x can be both a real scalar and a one-dimensional real vector? (Probably, since physical vectors are written just like regular numbers)
### 2.5. Set builder notation [EXTENSION]
The set builder notation allows the user to express how to build a new set from an existing set. The in expression will adjust accordingly. This will generate an equation or inequality.

Syntax: `{Expression|Conditions}`
Examples:

Set|Syntax|Result|Examples
-|-|-|-
Positive multiples of 3|{3x\|x in {Z+}}|x/3>0|[3,6,9,33,888...]
Fractions smaller than 1|{x\|x in {Q}\|x<1}|[1/2,1/3,6/11,34/97...]

**Question**: Should \| or , be used to separate conditions?

## 3. Assumptions

### 3.1. nerdamer.assume

It expects a string representing an equation or an inequality (see #251) or an in statement and assumes that the expression stays true.
Also, if the string represents a set, then all following operations are expected to fall within the set.
```js
nerdamer.assume('x in {P}');
nerdamer('pfactor(x)'); //x
nerdamer.assume('x < 1'); //ERROR: x cannot be both a prime and smaller than 1
```

```js
nerdamer.assume('{R}');
nerdamer('sqrt(-1)'); //ERROR: Only real operations allowed!
```
### 3.2. nerdamer.unassume
Expects a string representing a variable or an empty string, null or undefined.
If a variable is received, then it resets a variable's assumptions so that the variable can be reused for different operations.
If an empty string, null or undefined is received, then all assumptions are invalidated.
```js
nerdamer.assume('x in {P}');
nerdamer('pfactor(x)'); //x
nerdamer.unassume('x');
nerdamer('pfactor(x)'); //pfactor(x)
nerdamer.assume('x in {P}');
nerdamer.unassume();
nerdamer('pfactor(x)'); //pfactor(x)
```

**Question**: This method needs a better name. Any ideas?
### 3.3. nerdamer(assumptions)
nerdamer(expression, subs, option, location, **assumptions**)
This new argument expects an array. This array of assumptions controls how nerdamer simplifies expressions.
```js
nerdamer('sqrt(x^2)', undefined, undefined, undefined, ['x in {C}']); //sqrt(x^2)
```
**Question**: Probably can simplify sqrt(x^2) into some expression with realpart and imagpart? (Probably)
### 3.4. nerdamer(expression) extended
In conjunction with #203 (btw that issue is not really related to the demo since the idea is to take features in the demo into the library).
```js
nerdamer('abs(x);x in {C}'); //sqrt(realpart(x)^2+imagpart(x)^2)
nerdamer('x:in {C}'); //same as nerdamer.assume('x in {C}');
```
## 4. Boolean operators
Actually required for the above, but since they are this issue's starring ideas, I decided to move this down to here.
(Not actually, just forgot to write about this)

To anyone reading this, these should be familiar anyways, so I will just outline the ideas.

- and (infix if operator, 2+ arguments if function)
- or (infix if operator, 2+ arguments if function)
- not (prefix if operator, 1 argument if function)
- xor (infix if operator, 2 arguments if function)

And the optional ones:

- nand (infix if operator, 2+ arguments if function)
- nor (infix if operator, 2+ arguments if function)
- xnor (infix if operator, 2 arguments if function)

They take Booleans for input and output.
Operator precedence are the same as in JavaScript.
They only evaluate when all arguments are real/complex numbers, vectors or matrices.
For anything that is not 0, undefined or null, per usual JavaScript rules, it is interpreted as 1.

Examples:
```js
nerdamer.assume('x in {C} and realpart(x) < 0');
nerdamer.assume('y in {R} or (y in {C} and realpart(x) > 0)');
```

These operations also extend to inequalities, equations, intervals, in statements with the same logical meaning.

**Question**: Operators (preferred) or functions?
## 5. Domains and range of functions [EXTENSION]
To prevent input that make no sense when they are passes into functions.
Currently throwing errors in the implementation are required, but Mathematics again helps here.
Domains, co-domains and range of functions are basically assumptions for function input and output.
This helps validate values being inputted to a function.
### 5.1. nerdamer.setFunction
nerdamer.setFunction(function_name, param_array, function_body, *domain*)

The domain can be an array of equations, inequalities or in statements.
The range is then calculated by nerdamer.
### 5.2. domain and range
These two functions output the domain and the range of a function f,
one single value for single-parameter functions, multiple values for multi-parameter functions.

So, the domain and range can be viewed externally instead of limiting to internal use.
### 5.3. And more
I might write an issue about function analysis later, covering more of these things.
Stopping here for now.

## 6. Final words

A lot to digest, I know. However, these suggestions can help retain correctness of nerdamer calculations.

Merry Christmas, again. Thanks for this great and helpful library.

I will continue implementing the gcd/lcm PR, will try to take time from my busy schedule.

Bye for now.