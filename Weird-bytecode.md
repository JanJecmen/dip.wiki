* redundant guard_fun_
* push push pop pop = NOP

```
> rir.disassemble(rir.compile(function() 1 + 2 + 4))
0x34aadb8
   guard_fun_  + == 0x25c9ab0
   guard_fun_  + == 0x25c9ab0
   push_  43 # [1] 3
   push_  42 # [1] 4
   ~~ TOS : const(10), 
   pop_ 
   ~~ TOS : const(10), 
   pop_ 
   push_  44 # [1] 7
   ret_ 
```

***

* pick(1) pick(1) = NOP

```
> source("../benchmarks/shootout/nbody/nbody.r")
> advance
function(dt) {
    # ...
    diag(mag) <- 0
    # ...
}
> rir.disassemble(rir.compile(advance))
   ...
   guard_fun_  <- == 0x25c4128
   push_  2532 # [1] 0
   set_shared_ 
   ldvar_  2531 # mag
   pick_  1
   pick_  1
   make_unique_ 
   put_  1
   ldfun_  2533 # diag<-
   put_  2
   call_stack_  2 [ _ value]
        -> `diag<-`(`*.placeholder.setter.*`, value = `*.placeholder.setter.*`)
   stvar_  2531 # mag
   ...
```


