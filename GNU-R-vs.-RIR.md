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


***

## AST calls

GNU R AST interpreter!
```
> f
function(x) {}
> g
function(x) f(x)
> system.time(for (i in 1:10000000) g(i))
   user  system elapsed 
  4.184   0.008   4.196
```

vs. GNU R bytecode
```
> f
function(x) {}
<bytecode: 0x2042158>
> g
function(x) f(x)
<bytecode: 0x1f0bd78>
> system.time(for (i in 1:10000000) g(i))
   user  system elapsed 
  4.288   0.036   4.331
```

vs. RIR
```
> f
function(x) {}
<bytecode: 0x1743cc0>
> g
function(x) f(x)
<bytecode: 0x4210ad0>
> system.time(for (i in 1:10000000) g(i))
   user  system elapsed 
  5.864   0.008   5.883
```

- rirCallClosure: optimizing
- doCall: profileCall
- gnur uses cache (`smallcache`, `CACHE_ON_STACK`) for constants
- both call to `findFun`, `mkPROMISE` (gnur in `MAKEPROM` instruction, rir during `call_`)
- NewEnvironment, 2 begincontexts
- rir: maybe `closureArgumentAdaptor` -> `matchArgs`
- more function calls at C level?

***

Snippet from the `nbodies.r` benchmark:
```
advance <- function(dt) {
    dxx <- outer(body_x, body_x, "-")  # ~2x faster then nested for loops
    dyy <- outer(body_y, body_y, "-")
    dzz <- outer(body_z, body_z, "-")
    distance <- sqrt(dxx * dxx + dyy * dyy + dzz * dzz)
    mag <- dt / (distance * distance * distance)  # ~fast as distance^3
    diag(mag) <- 0
    body_vx <<- body_vx - as.vector((dxx * mag) %*% body_mass)
    body_vy <<- body_vy - as.vector((dyy * mag) %*% body_mass)
    body_vz <<- body_vz - as.vector((dzz * mag) %*% body_mass)
    body_x <<- body_x + dt * body_vx
    body_y <<- body_y + dt * body_vy
    body_z <<- body_z + dt * body_vz
}
```

GNU-R makes
* 3 calls to `outer`, each with 3 promises
* call to `sqrt` with a promise
* 3 calls to `as.vector` with 3 promises (each has a callbuiltin for `%*%`)

RIR makes
* 3 calls to `outer`, each with 3 promises
* call to `sqrt` w/o a promise
* call to `diag<-` w/o a promise
* 6 calls to `<<-`, each with 2 promises (one of them creates additional promise for `as.vector` that calls `%*%` w/o a promise)


