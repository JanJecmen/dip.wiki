Paper: http://homepage.divms.uiowa.edu/~luke/R/compiler/compiler.pdf

Sources: \<R source directory\>/src/library/compiler


## Compiler API

`compile` compiles an expression and returns its bytecode object. `cmpfun` compiles a closure. `cmpfile` compiles a source file, which is later to be loaded using `loadcmp`.

`disassemble` returns the disassembled bytecode of compiled object.


## Compiler details

### JIT levels

Controlled by the environment variable `R_ENABLE_JIT` (or by calling `enableJIT`)

The possible values and their meanings are

0 turn off JIT

1 compile closures before they are called the first time

2 same as 1, plus compile closures before duplicating (useful for packages that store closures in
lists, like lattice)

3 same as 2, plus compile all for(), while(), and repeat() loops before executing.


### Features

Stack machine

Single pass


### Constant folding

Function `constantFold(expr, cntx)`

* if `expr` is function call: constant fold iff the called function is one of `"+", "-", "*", "/", "^", "(", ">", ">=", "==", "!=", "<", "<=", "||", "&&", "!", "|", "&", "%%", "c", "rep", ":", "abs", "acos", "acosh", "asin", "asinh", "atan", "atan2", "atanh", "ceiling", "choose", "cos", "cosh", "exp", "expm1", "floor", "gamma", "lbeta", "lchoose", "lgamma", "log", "log10", "log1p", "log2", "max", "min", "prod", "range", "round", "seq_along", "seq.int", "seq_len", "sign", "signif", "sin", "sinh", "sqrt", "sum", "tan", "tanh", "trunc", "baseenv", "emptyenv", "globalenv", "Arg", "Conj", "Im", "Mod", "Re", "is.R"`, not shadowed, and all arguments are constant-foldable
* if `expr` is symbol: constant fold iff it is one of `"pi", "T", "F"` and not shadowed at compile time
* if it is promise or bytecode: signal error
* otherwise check: constant fold iff mode is one of `"numeric", "logical", "NULL", "complex", "character"` and length is at most 10


### Compilation environment


### Context

Carries along information about whether the expression appears in tail position and should be followed by a return or, whether the result is ignored, or whether the expression is contained in a loop. The context object also contains current compiler option settings as well as functions used to issue warnings or signal errors.


### Code buffer


### Inlining

Inlining handlers for particular functions installed and, when compiling function calls, if available and permitted by optimization level, used instead of standard call mechanism

Level 0: No inlining.

Level 1: Functions in the base packages found through a namespace that are not shadowed by
function arguments or visible local assignments may be inlined.

Level 2 (default): In addition to the inlining permitted by Level 1, functions that are syntactically special
or are considered core language functions and are found via the global environment at compile
time may be inlined.

Level 3: Any function in the base packages found via the global environment may be inlined.

The syntactically special and core language functions are: `languageFuns <- c("^", "~", "<", "<<-", "<=", "<-", "=", "==", ">", ">=",
"|", "||", "-", ":", "!", "!=", "/", "(", "[", "[<-", "[[",
"[[<-", "{", "@", "$", "$<-", "*", "&", "&&", "%/%", "%*%",
"%%", "+",
"::", ":::", "@<-",
"break", "for", "function", "if", "next", "repeat", "while",
"local", "return", "switch")`


### R functions

Closures vs. BUILTIN vs. SPECIAL - Builtin functions have all their arguments evaluated and passed to the internal function, in accordance with call-by-value, whereas special functions pass the unevaluated arguments to the internal function.

Builtin functions are (`Filter(function(x) typeof(get(x)) == "builtin", builtins())`):

`xtfrm`, `untracemem`, `unclass`, `trunc`, `trigamma`, `tracemem`, `tanpi`, `tanh`, `tan`, `sum`, `.subset2`, `.subset`, `storage.mode<-`, `standardGeneric`, `sqrt`, `sinpi`, `sinh`, `sin`, `sign`, `seq_len`, `seq.int`, `seq_along`, `retracemem`, `Re`, `range`, `prod`, `proc.time`, `.primUntrace`, `.primTrace`, `.Primitive`, `pos.to.env`, `oldClass<-`, `oldClass`, `nzchar`, `nargs`, `names<-`, `names`, `Mod`, `min`, `max`, `log2`, `log1p`, `log10`, `list`, `lgamma`, `levels<-`, `length<-`, `length`, `lazyLoadDBfetch`, `is.symbol`, `is.single`, `isS4`, `is.recursive`, `is.raw`, `is.pairlist`, `is.object`, `is.numeric`, `is.null`, `is.nan`, `is.name`, `is.na`, `.isMethodsDispatchOn`, `is.matrix`, `is.logical`, `is.list`, `is.language`, `is.integer`, `is.infinite`, `is.function`, `is.finite`, `is.expression`, `is.environment`, `is.double`, `is.complex`, `is.character`, `is.call`, `is.atomic`, `is.array`, `invisible`, `interactive`, `Im`, `globalenv`, `gc.time`, `gamma`, `.Fortran`, `floor`, `.External.graphics`, `.External2`, `.External`, `expm1`, `exp`, `environment<-`, `enc2utf8`, `enc2native`, `emptyenv`, `dimnames<-`, `dimnames`, `dim<-`, `dim`, `digamma`, `cumsum`, `cumprod`, `cummin`, `cummax`, `cospi`, `cosh`, `cos`, `Conj`, `class<-`, `class`, `ceiling`, `.Call.graphics`, `.Call`, `.cache_class`, `.C`, `c`, `browser`, `baseenv`, `attributes<-`, `attributes`, `attr<-`, `attr`, `atanh`, `atan`, `as.raw`, `as.numeric`, `as.logical`, `as.integer`, `asinh`, `asin`, `as.environment`, `as.double`, `as.complex`, `as.character`, `as.call`, `Arg`, `anyNA`, `any`, `all`, `acosh`, `acos`, `abs`, `+`, `%%`, `%*%`, `%/%`, `&`, `*`, `(`, `/`, `!=`, `!`, `:`, `-`, `|`, `>=`, `>`, `==`, `<=`, `<`, `^`

Special functions are (`Filter(function(x) typeof(get(x)) == "special", builtins())`):

`while`, `UseMethod`, `switch`, `substitute`, `signif`, `round`, `return`, `repeat`, `rep`, `quote`, `on.exit`, `next`, `missing`, `log`, `.Internal`, `if`, `function`, `forceAndCall`, `for`, `expression`, `call`, `break`, `&&`, `$<-`, `$`, `@<-`, `@`, `{`, `[[<-`, `[[`, `[<-`, `[`, `||`, `=`, `<-`, `<<-`, `~`


## Instructions

* `RETURN.OP`, `RETURNJMP.OP` - return (long jump may be needed)
* `GOTO.OP` - unconditional jump to label
* `BRIFNOT.OP` - conditional jump
* `POP.OP` - pop stack top (eg. when evaluating sequence `{`)
* `DUP.OP`, `DUP2ND.OP` - duplicate top of stack or second under top
* `STARTLOOPCNTXT.OP`, `ENDLOOPCNTXT.OP` - to support non-local jumps in loops (start gets label after loop, end cleans up)
* `STARTFOR.OP`, `STEPFOR.OP`, `ENDFOR.OP` - for loop init, advance and clean up
* `LDCONST.OP` - get constant from constant pool at given index and push to the stack; common consts use `LDNULL.OP`, `LDTRUE.OP`, `LDFALSE.OP`; after load, set NAMED to 2 (ie. make the const read-only)
* `GETVAR.OP`, `GETVAR_MISSOK.OP` - get symbol from constant pool at given index, look up its bound value (missing ok or not)
* `DDVAL.OP`, `DDVAL_MISSOK.OP` - handles `..n` variables (missing ok or not)
* `SETVAR.OP` - 
* `GETFUN.OP` - for calls where the function is represented by a symbol (given as constant pool index)
* `GETBUILTIN.OP`, `GETINTLBUILTIN.OP` - when compiling builtin (possibly `.Internal`)
* `CHECKFUN.OP` - when calling function not represented by symbol, checks that top of stack is a function after evaluating the function expression
* `MAKEPROM.OP` - when compiling general argument, create promise after generating code for the argument (for closures, for builtins execute and push result, for special do nothing)
* `DOMISSING.OP` - when compiling missing arguments
* `DODOTS.OP` - when compiling `...` argument
* `SETTAG.OP` - when compiling call arguments, set tag (for named arguments)
* `PUSHARG.OP` - push evaluated argument when compiling builtin call
* `PUSHCONSTARG.OP` - push general constant argument; common consts use `PUSHNULLARG.OP`, `PUSHTRUEARG.OP`, `PUSHFALSEARG.OP`
* `CALL.OP` - do function call, call expression passed as index into constant pool
* `CALLBUILTIN.OP` - do builtin call
* `CALLSPECIAL.OP` - do special call
* `MAKECLOSURE.OP` - creates closure (`function` expression)
* `UPLUS.OP`, `UMINUS.OP`, `SQRT.OP`, `EXP.OP` - basic arithmetic with one operand (given as single constant pool index)
* `ADD.OP`, `SUB.OP`, `MUL.OP`, `DIV.OP`, `EXPT.OP` - basic arithmetic with two operands (given as single constant pool index)
* `LOG.OP`, `LOGBASE.OP` - one / two argument version of logarithm, currently SPECIAL (not BUILTIN)
* `MATH1.OP` - one argument math functions, gets constant pool index of call expression and math function pointer; these are: `c("floor", "ceiling", "sign", "expm1", "log1p", "cos", "sin", "tan", "acos", "asin", "atan", "cosh", "sinh", "tanh", "acosh", "asinh", "atanh", "lgamma", "gamma", "digamma", "trigamma", "cospi", "sinpi", "tanpi")`
* `EQ.OP`, `NE.OP`, `LT.OP`, `LE.OP`, `GE.OP`, `GT.OP` - relational two argument functions
* `AND.OP`, `OR.OP` - vectorized `&` and `|`
* `NOT.OP` - one argument negation `!`
* `DOTSERR.OP` - for wrong `...` usage
* `STARTASSIGN.OP` - 
* `ENDASSIGN.OP` - 
* `STARTSUBSET.OP` - 
* `DFLTSUBSET.OP` - 
* `STARTSUBASSIGN.OP` - 
* `DFLTSUBASSIGN.OP` - 
* `STARTC.OP` - 
* `DFLTC.OP` - 
* `STARTSUBSET2.OP` - 
* `DFLTSUBSET2.OP` - 
* `STARTSUBASSIGN2.OP` - 
* `DFLTSUBASSIGN2.OP` - 
* `DOLLAR.OP` - 
* `DOLLARGETS.OP` - 
* `ISNULL.OP`, `ISLOGICAL.OP`, `ISINTEGER.OP`, `ISDOUBLE.OP`, `ISCOMPLEX.OP`, `ISCHARACTER.OP`, `ISSYMBOL.OP`, `ISOBJECT.OP`, `ISNUMERIC.OP` - predicates for `is.xyz` calls
* `VECSUBSET.OP` - 
* `MATSUBSET.OP` - 
* `VECSUBASSIGN.OP` - 
* `MATSUBASSIGN.OP` - 
* `AND1ST.OP`, `AND2ND.OP`, `OR1ST.OP`, `OR2ND.OP` - for short-circuiting evaluation of `&&` and `||`
* `VISIBLE.OP`, `INVISIBLE.OP` - do / do not display returned value
* `SETVAR2.OP` - 
* `STARTASSIGN2.OP` - 
* `ENDASSIGN2.OP` - 
* `SETTER_CALL.OP` - 
* `GETTER_CALL.OP` - 
* `SWAP.OP` - 
* `SWITCH.OP` - 
* `STARTSUBSET_N.OP` - 
* `STARTSUBASSIGN_N.OP` - 
* `VECSUBSET2.OP` - 
* `MATSUBSET2.OP` - 
* `VECSUBASSIGN2.OP` - 
* `MATSUBASSIGN2.OP` - 
* `STARTSUBSET2_N.OP` - 
* `STARTSUBASSIGN2_N.OP` - 
* `SUBSET_N.OP` - 
* `SUBSET2_N.OP` - 
* `SUBASSIGN_N.OP` - 
* `SUBASSIGN2_N.OP` - 
* `DOTCALL.OP` - `.Call` handling
* `COLON.OP`, `SEQALONG.OP`, `SEQLEN.OP` - sequences, eg. `1:10`, `seq_along` and `seq_len`
* `BCMISMATCH.OP`, `PRINTVALUE.OP`, `GETGLOBFUN.OP`, `GETSYMFUN.OP`, `DOLOOPNEXT.OP`, `DOLOOPBREAK.OP`, `SETLOOPVAL.OP` - not used
