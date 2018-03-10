https://github.com/jiggzson/nerdamer/blob/143485763058ecc16278de4ba251c518112115f1/nerdamer.core.js#L280
It seems that the special name "constants" can collide with a variable named "constants".

Where is this function used?
https://github.com/jiggzson/nerdamer/blob/c354601a3d32a1d45a4df5b99914e07c18985482/Algebra.js#L2401
This function is used by the difference of squares factorization.

Lemme see... 😈
factor(constants^2*x^2-1) => -1+constants^2*x^2
Yup, it is treated as if it were a constant.

Verdict: Never use special names that can collide with variables. That is 403 Forbidden. (geddit?)