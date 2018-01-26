## 1. Problem
Some simplification rules require a variable to not be a value.
For instance: x/x = 1 when x <> 0

Currently, when nerdamer encounters x/x, it evaluates to 1, with no warnings.
This results in
nerdamer("x/x").sub("x", 0).toString() => "1"
nerdamer("0/0").toString() => *(DivisionByZero thrown)*

Compare this to Wolfram Alpha:
"0/0" => "(undefined)"
"let f(x) = x/x, evaluate f(0)" => "(undefined)"

There should be some kind of mechanism to track down forbidden values.

## 2. Syntax
IF(condition1, expression1)
IF(condition1, expression1, expression2)
IF(condition1, expression1, condition2, expression2)
IF(condition1, expression1, condition2, expression2, expression3)
IF(condition1, expression1, condition2, expression2, condition3, expression3)
IF(condition1, expression1, condition2, expression2, condition3, expression3, expression4)
...

I am redefining the IF function to tackle this problem. 
It now has a variable number of arguments.
Each odd numbered argument that is not the last represent a condition.
All other arguments represent an expression that may be returned based on the conditions.

## 3. How to evaluate
When this piecewise function is evaluated, the first condition is checked.
If it succeeds, the argument immediately following the condition is returned.
If it fails, then the next condition is checked.
This checking process is repeated until either a condition passes or the last condition fails.
When the last condition fails and the total number of arguments is odd, then the last argument is returned.
When the last condition fails and the total number of arguments is even, then an UndefinedError is thrown for the value.

## n. By the way
https://github.com/jiggzson/nerdamer/blob/d469365a4d75412faf5513ab57562942f4c07cdb/nerdamer.core.js#L5052
Also typo in comment.