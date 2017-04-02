## Loop contexts

RIR creates loop context for every `beginloop_` instruction. GNU-R optimizes the cases where calls to `next` and `break` can only be local jumps and context is not needed.

GNU-R:
```
> f
function() { x <- 0; for (i in 1:100) for (j in 1:100) for (k in 1:100) x <- x + i + j + k; cat("x is", x, "\n") }
<bytecode: 0x3719878>
> system.time(f())
x is 151500000 
   user  system elapsed 
  0.048   0.000   0.051 
```

RIR:
```
> f
function() { x <- 0; for (i in 1:100) for (j in 1:100) for (k in 1:100) x <- x + i + j + k; cat("x is", x, "\n") }
<bytecode: 0x2895e00>
> system.time(f())
x is 151500000 
   user  system elapsed 
  0.540   0.000   0.542
```


## Guard function

RIR uses `guard_fun_` instruction. GNU-R checks only at compile time and assumes that no redefinitions happen.

GNU-R:
```
> f
function (a, b) if (a - b < 0L) a else b
<bytecode: 0x411e030>
> disassemble(f)
list(.Code, list(8L, GETVAR.OP, 1L, GETVAR.OP, 2L, SUB.OP, 3L, 
    LDCONST.OP, 4L, LT.OP, 5L, BRIFNOT.OP, 0L, 17L, GETVAR.OP, 
    1L, RETURN.OP, GETVAR.OP, 2L, RETURN.OP), list(if (a - b < 
    0L) a else b, a, b, a - b, 0L, a - b < 0L))
> system.time(for (i in 1:2000000L) f(i, 17L))
   user  system elapsed 
  0.940   0.004   0.947 
```

RIR:
```
> f
function (a, b) if (a - b < 0L) a else b
<bytecode: 0x3351f70>
> rir.disassemble(f)
   guard_fun_  if == 0x232e668
   guard_fun_  < == 0x2333420
   guard_fun_  - == 0x2333a08
   ldvar_  2503 # a
   ldvar_  2504 # b
   sub_ 
   push_  2513 # [1] 0
   lt_ 
   asbool_ 
   brtrue_  0
   ldvar_  2504 # b
   br_  1
0:
   ldvar_  2503 # a
1:
   ret_ 
> system.time(for (i in 1:2000000L) f(i, 17L))
   user  system elapsed 
  1.356   0.004   1.359
```


## Constant folding

GNU-R uses constant folding (but no constant propagation)


## Allocations






