Issues that I have no time to write about:
- Vector accumulators
    - sum(vector)
    - product(vector)
- Vector deconstruction
    - [a,b,c] := solveEquations([a+b=1/2,a+c=1/3,b+c=1/4])
    - Also matrix deconstruction
- solveEquations with params equations
    - solveEquations(a+b=1/2,a+c=1/3,b+c=1/4)
- UnicodeMath parser
    - Parse pretty math
    - nerdamer('|a|') // abs(a)
- nerdamer.setSymbol
    - analogy to setVar but only evaluated when evaluate()
    - https://github.com/jiggzson/nerdamer/issues/244#issuecomment-331929232
    - Why not above: it should be the variable that is deferred, not the function
    - Also nerdamer('g') still=> 9.81
    ```js
    nerdamer.setSymbol('a','5^4');
    var expr = nerdamer('a+2'); //a+2
    expr.evaluate(); //627
    ```
- Revisit [#136](https://github.com/jiggzson/nerdamer/issues/136)
- Can I get Contributor tag?
- Revisit #299: asinh(sinh(3)) NOT fixed
- (#289) log(243,3) => 4.999999999999999
- (#270) nthroot(2,2) => TypeError: Object doesn't support property or method 'clone'
- Revisit #259
- Revisit #256
