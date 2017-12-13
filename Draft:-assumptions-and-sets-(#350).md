To: @jiggzson Merry Christmas!!!! 🎄🎅🎁☃️❄️
Here is my "gift" 🎁 for you. 😃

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

#### 2.1.1. nerdamer.assume
It expects an equation or an inequality (see #251) or an in statement (see below) and assumes that equation or inequality stays true.
```js
nerdamer.assume('x∈ℙ');
nerdamer('pfactor(x)'); //x
```