## Loop contexts

RIR creates loop context for every `beginloop_` instruction. GNU-R optimizes the cases where calls to `next` and `break` can only be local jumps and context is not needed.

GNU-R:
```
> f
function() for (i in 1:100) for (j in 1:100) for (k in 1:1000) NULL
<bytecode: 0x2696388>
> system.time(f())
   user  system elapsed 
  0.132   0.000   0.133
```

RIR:
```
> f
function() for (i in 1:100) for (j in 1:100) for (k in 1:1000) NULL
<bytecode: 0x30b04c0>
> system.time(f())
   user  system elapsed 
  2.544   0.000   2.557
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


## Function calls

GNU-R:
```
> f
function() {}
<bytecode: 0x2660d60>
> system.time(for (i in 1:10000000) f())
   user  system elapsed 
  1.712   0.108   1.831
```

RIR:
```
> f
function() {}
<bytecode: 0x2aff0a8>
> system.time(for (i in 1:10000000) f())
   user  system elapsed 
  2.332   0.036   2.374
```


## Constant folding

GNU-R uses constant folding (but no constant propagation)


## Allocations

RIR's `BINOP` allocates a new vector every time. Maybe if operands were temporaries we could reuse them.


### Constant arguments

GNU-R has `PUSHCONSTARG` instruction that saves the creation of a promise.

GNU-R:
```
> disassemble(cmpfun(function() f(2)))
Note: no visible global function definition for 'f' 
list(.Code, list(8L, GETFUN.OP, 1L, PUSHCONSTARG.OP, 2L, CALL.OP, 
    0L, RETURN.OP), list(f(2), f, 2))
```

RIR:
```
> rir.disassemble(rir.compile(function() f(2)))
   ldfun_  1 # f
   call_ [ 0] 
        -> f(2)
           Prof : [0, <0> ]
   ret_ 
------------------------
@0
   push_  2 # [1] 2
   ret_
```

