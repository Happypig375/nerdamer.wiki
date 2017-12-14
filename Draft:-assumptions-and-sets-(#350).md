To: @jiggzson Merry Christmas!!!! 🎄🎅🎁☃️❄️
Here is my "gift" 🎁 for you. 😃

Note: All syntax are temporary and can be changed anytime.

## 1. Why
See this: sqrt(x^2) => abs(x)
But: sqrt(i^2) => i, abs(i) => 1
Does this mean that this simplification is invalid?
No, because this simplification is defined for real numbers, but I provided an imaginary number.
However, there is no differentiating between simplification of real variables and complex variables, so this happens.

## 2. What
A way to differentiate between real and complex variables would be helpful in this situation.

### 2.1. Defining variables with assumptions
Being able to assign a variable with an assumption helps in simplifying correctly.

#### 2.1.1. Sets
In Mathematics, sets are used to constrain the value of a variable.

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

**Question**: An alternative syntax is literal B, C, N..., although accidental use would be possible, should we use the above syntax (preferred) or this?

The sets ℚ, ℝ, and ℤ can be used in conjunction with + or - to constrain the value even more, limiting to only the values with the specified sign, excluding 0.
For the set of natural numbers excluding zero, use ℤ+, which denote the set of positive integers.

Symbol|Syntax|Set|Values
-|-|-|-
ℚ+|{Q+}|Positive rationals|[7/3,5/7,56/67,444/445...]
ℝ-|{R-}|Negative reals|[-pi,-sqrt(56),-e^pi,-pi^e,-5^(6/7)...]
ℤ-|{Z-}|Negative integers|[-6,-11,-888,-77777,-87425425824753486...]

**Question:** Given a set S, should we allow syntax:
a) {S+}
b) {+S}
c) {S+} and {+S}
? (no bias here)

#### 2.1.2. The in statement
To denote that a variable is in a set, the in statement is used.
For example:

Statement|In statement|Syntax
-|-|-
x is a prime number.|x∈ℙ|x in {P}
x is a negative real number.|x∈ℝ-|x in {R-}
x is a positive integer.|x∈ℤ+|x in {Z+}

**Question**: Given a set S, use syntax x in {S} (preferred) or in(x, {S})?

It expects an equation or an inequality (see #251) or an in statement (see below) and assumes that equation or inequality stays true.
```js
nerdamer.assume('');
nerdamer('pfactor(x)'); //x
```