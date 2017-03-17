* left brace sequencing function `{`
    * `{}` is `NULL`
    * `{a; b; c}` evaluates a, b, c and its value is that of c
* closure constructor `function`
    * bundle together the formals, compiled body, and the current environment
    * only if cannot call browser
    * only compiles body, not default argument expressions
* left parenthesis function `(`
    * only if exactly one argument and not `...`
* `.Internal` function
    * builtin internal as builtins
    * otherwise as special
* `local` function
    * `local(expr)` ~ `(function() expr)()`
    * convert and then compile
* `return` function
    * for `...`, missing or more than one argument, compile as special
    * otherwise compile `NULL` or arg and return or returnjmp
* `if` expressions
    * constant-fold the test (if (FALSE) ...)
    * compile test -> brifnot ELSE -> compile then -> goto END -> ELSE -> compile else -> END
    * (or missing else branch alternative / tail position - no need for goto)
* `&&` and `||` expressions
    * compile lop -> and1st LABEL -> compile rop -> and2nd -> LABEL
    * compile lop -> or1st LABEL -> compile rop -> or2nd -> LABEL
* loops
    * `break` and `next` for loops
    * `repeat` loops
    * `while` loops
        * check if context necessary
    * `for` loops
        * also init, step and end
    * all loops
        * possible to avoid contexts if break and next only in toplevel contexts (by using goto)
* others
    * `+` `-` `*` `/` `^` `exp` `sqrt` `==` `!=` `<` `>` `<=` `>=` `&` `|` `!`
        * cmpprim1/2
    * `log`
        * special, but for calls with one / two unnamed args use log and logbase instructions
    * `floor ceiling sign expm1 log1p cos sin tan acos asin atan cosh sinh tanh acosh asinh atanh lgamma gamma digamma trigamma cospi sinpi tanpi`
        * use math1 instruction
    * `atan2 besselY beta choose drop inherits is.vector lbeta lchoose nchar polyroot typeof vector which.max which.min is.loaded identical dbinom dcauchy dgeom dhyper dlnorm dlogis dnorm dpois dunif dweibull fft mvfft pbinom pcauchy pgeom phyper plnorm plogis pnorm ppois punif pweibull qbinom qcauchy qgeom qhyper qlnorm qlogis qnorm qpois qunif qweibull rbinom rcauchy rgeom rhyper rlnorm rlogis rnorm rpois rsignrank runif rweibull rwilcox ptukey qtukey`
        * use simple .Internal inlining (get rid of wrapper by setting defaults)
    * `is.xyz` functions
    * calling C functions
        * `.Call`
        * arguments up to 16 accummulated on the stack (not allocated)
    * generating integer sequences
        * `:` `seq_along` `seq_len`
        * use cmpprim1/2
    * controlling warnings
        * `::` `:::`
        * to avoid undef vars warnings
        * convert symbols to strings
        * `with`, `require` - turn off warnings for them
* `switch` function
* assignments
    * `<-`
    * `=`
    * `<<-`
    * `$`
* subset
    * `[`
    * `[[`
