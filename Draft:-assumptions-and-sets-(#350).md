To: @jiggzson Merry Christmas!!!! 🎄🎅🎁☃️❄️
Here is my "gift" 🎁 for you. 😃

Note: All syntax are temporary and can be changed anytime.
Note: [EXTENSION] means that it is an extension inside this proposal, not implementing is OK.

## 1. The problem
See this: sqrt(x^2) => abs(x)
But: sqrt(i^2) => i, abs(i) => 1
Does this mean that this simplification is invalid?
No, because this simplification is defined for real numbers, but I provided an imaginary number.
However, there is no differentiating between simplification of real variables and complex variables, so this happens. A way to differentiate between real and complex variables would be helpful in this situation.

## 2. Defining variables with assumptions
Being able to assign a variable with an assumption helps in simplifying correctly.

### 2.1. Sets
In Mathematics, sets are used to constrain the value of a variable.
I thought of a syntax which is currently usused and resembles sets.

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

### 2.4. Set builder notation [EXTENSION]
The set builder notation allows the user to express how to build a new set from an existing set. The in expression will adjust accordingly. This will generate a vector of equations and/or inequalities.

Syntax: `{Expression|Conditions}`
Examples:

Set|Syntax|Result|Examples
-|-|-|-
Positive multiples of 3|{3x|x in {Z+}}|[x/3>0]|[3,6,9,33,888...]

It expects an equation or an inequality (see #251) or an in statement (see below) and assumes that equation or inequality stays true.
```js
nerdamer.assume('');
nerdamer('pfactor(x)'); //x
```