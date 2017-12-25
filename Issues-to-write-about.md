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
    - Contribute to gh-pages branch should do it
- Revisit #299: asinh(sinh(3)) NOT fixed
- (#289) log(243,3) => 4.999999999999999
- (#270) nthroot(2,2) => TypeError: Object doesn't support property or method 'clone'
- Revisit #259
- Revisit #256
- Do #185
- Subscript numbers at the end of variables
    - x0 latex=> x_0, but make x_0 remain as x\_0
- Push forward #230
    - Unit table
    - evaluate with units
- Push forward #221
    - Use sum function for underlying representation of decimals? (Relies on sum with Infinity, also maybe move sum to core??)
    - Rewrite of most of nerdamer?
- Ref & copy ideas from Algebrite issues
- Revisit #232
- Revisit #238, #190
- (#196) Re-add "giving them instant CAS capabilities."
- Check #196 for bugs
- Update #183
- Revisit #164: Sort function is not good enough
- Push forward #155
    - Syntax: lim(expr, var, val, dir)
    - Examples from blackpenredpen
- arcsin, arccos, arsinh, arcosh etc
- Wiki nerdamer.core.js page - add to documentation
- Add wiki page - issues of historical importance
    - Esp: #88
- Unify vectors and matrices into Symbol class
- Egyptian fraction expansion
- Revisit #199