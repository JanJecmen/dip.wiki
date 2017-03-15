```
RIR
	> `+`
	function (e1, e2)  .Primitive("+")
	> f <- function (n) n + 1
	> f(3)
	[1] 4
	> f
	function (n) n + 1
	<bytecode: 0x220c220>
	> rir.disassemble(f)
	0x1b73c28
	   guard_fun_  + == 0x9eeab0
	   ~~ argument
	   ldvar_  39 # n
	   push_  612 # [1] 1
	     # n + 1
	   ~~ TOS : Any, const(10), 
	   add_ 
	   ret_ 
	> `+` <- function(a, b) a - b
	> `+`
	function(a, b) a - b
	> f(3)
	R: rir/src/interpreter/interp.c:1626: ins_guard_fun_: Assertion `val == expected' failed.
	Aborted (core dumped)

CUSTOM
	> `+`
	function (e1, e2)  .Primitive("+")
	> f <- function (n) n + 1
	> f(3)
	[1] 4
	> f
	function (n) n + 1
	<bytecode: 0x18d86a8>
	> compiler::disassemble(f)
	list(.Code, list(8L, GETVAR.OP, 1L, LDCONST.OP, 2L, ADD.OP, 0L, 
	    RETURN.OP), list(n + 1, n, 1))
	> `+` <- function(a, b) a - b
	> `+`
	function(a, b) a - b
	> f(3)
	[1] 4
	> 
	> f <- compiler::cmpfun(function (n) n + 1)
	> f
	function (n) n + 1
	<bytecode: 0x15de108>
	> compiler::disassemble(f)
	list(.Code, list(8L, GETFUN.OP, 1L, MAKEPROM.OP, 2L, PUSHCONSTARG.OP, 
	    3L, CALL.OP, 0L, RETURN.OP), list(n + 1, `+`, list(.Code, 
	    list(8L, GETVAR.OP, 0L, RETURN.OP), list(n)), 1))
	> f(3)
	[1] 2
	> 
```