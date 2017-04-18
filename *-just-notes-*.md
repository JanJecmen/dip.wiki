
```
execute <- function(FUN) {
    envir <- parent.frame(2)
    FUN <- get(as.character(FUN), mode = "function", envir = envir)
    return(FUN)
}
```
gnur: 7 promises, rir: 9 promises


- constant folding: nedelaj propagation, jenom ciste folding: symbol se najde a zkusi foldnout, call foldne vsechny argumenty a provede call (jen pro dany fce), jinak pokud je to dost maly...

- guard_fun_: tahnou s sebou cenv, v nem hledaji jestli neco neprekryva (plus ruzny option atp.); do rir bude potreba zrusit guardy, pri kompilaci si vytvorit env, pak misto generovani guardu zkontrolovat, jestli jde inline

- co ma gnur a nema rir: operace (&, |), switch, math1, :

- non-local break a next: priklad

```
function () {
    while (T) {
         f(if (a) break else 25)
    }
}
```


### loop contexts

```
> f
function() { x <- `break`; while (TRUE) x() }
> f <- cmpfun(f)
> disassemble(f)
list(.Code, list(8L, GETVAR.OP, 1L, SETVAR.OP, 2L, POP.OP, LDTRUE.OP, 
    BRIFNOT.OP, 3L, 17L, GETFUN.OP, 2L, CALL.OP, 4L, POP.OP, 
    GOTO.OP, 6L, LDNULL.OP, INVISIBLE.OP, RETURN.OP), list({
    x <- `break`
    while (TRUE) x()
}, `break`, x, while (TRUE) x(), x()))
> f()
Error in f() : no loop for break/next, jumping to top level
> 
>
> g <- cmpfun(function() { `break` <- `+`; while (TRUE) foo(break) })
Note: no visible global function definition for 'foo' 
> disassemble(g)
list(.Code, list(8L, GETVAR.OP, 1L, SETVAR.OP, 2L, POP.OP, STARTLOOPCNTXT.OP, 
    3L, LDNULL.OP, INVISIBLE.OP, RETURN.OP), list({
    `break` <- `+`
    while (TRUE) foo(break)
}, `+`, `break`, list(.Code, list(8L, LDTRUE.OP, BRIFNOT.OP, 
    1L, 14L, GETFUN.OP, 2L, MAKEPROM.OP, 3L, CALL.OP, 0L, POP.OP, 
    GOTO.OP, 1L, ENDLOOPCNTXT.OP), list(foo(break), while (TRUE) foo(break), 
    foo, list(.Code, list(8L, GETFUN.OP, 1L, CALL.OP, 0L, RETURN.OP), 
        list(break, `break`))))))
```


