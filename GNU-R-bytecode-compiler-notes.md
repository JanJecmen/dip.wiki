Paper: http://homepage.divms.uiowa.edu/~luke/R/compiler/compiler.pdf

Sources: \<R source directory\>/src/library/compiler


## Compiler API

`compile` compiles an expression and returns its bytecode object. `cmpfun` compiles a closure. `cmpfile` compiles a source file, which is later to be loaded using `loadcmp`.

## Compiler details

Stack machine

Single pass

Compilation environment

Context

Code buffer

Constant folding

Inlining - inlining handlers for particular functions installed and, when compiling function calls, if available and permitted by optimization level, used instead of standard call mechanism

R functions (ie. closures) vs. BUILTIN vs. SPECIAL


## Instructions

* `BCMISMATCH.OP` - 
* `RETURN.OP` - 
* `GOTO.OP` - unconditional jump to label
* `BRIFNOT.OP` - conditional jump
* `POP.OP` - 
* `DUP.OP` - 
* `PRINTVALUE.OP` - 
* `STARTLOOPCNTXT.OP` - 
* `ENDLOOPCNTXT.OP` - 
* `DOLOOPNEXT.OP` - 
* `DOLOOPBREAK.OP` - 
* `STARTFOR.OP` - 
* `STEPFOR.OP` - 
* `ENDFOR.OP` - 
* `SETLOOPVAL.OP` - 
* `LDCONST.OP` - get constant from constant pool at given index and push to the stack; common consts use `LDNULL.OP`, `LDTRUE.OP`, `LDFALSE.OP`; after load, set NAMED to 2 (ie. make the const read-only)
* `GETVAR.OP`, `GETVAR_MISSOK.OP` - get symbol from constant pool at given index, look up its bound value (missing ok or not)
* `DDVAL.OP`, `DDVAL_MISSOK.OP` - handles `..n` variables (missing ok or not)
* `SETVAR.OP` - 
* `GETFUN.OP` - for calls where the function is represented by a symbol (given as constant pool index)
* `GETGLOBFUN.OP` - 
* `GETSYMFUN.OP` - 
* `GETBUILTIN.OP` - 
* `GETINTLBUILTIN.OP` - 
* `CHECKFUN.OP` - when calling function not represented by symbol, checks that top of stack is a function after evaluating the function expression
* `MAKEPROM.OP` - 
* `DOMISSING.OP` - when compiling missing arguments
* `DODOTS.OP` - when compiling `...` argument
* `SETTAG.OP` - 
* `PUSHARG.OP` - 
* `PUSHCONSTARG.OP` - 
* `PUSHNULLARG.OP` - 
* `PUSHTRUEARG.OP` - 
* `PUSHFALSEARG.OP` - 
* `CALL.OP` - do function call, call expression passed as index into constant pool
* `CALLBUILTIN.OP` - 
* `CALLSPECIAL.OP` - 
* `MAKECLOSURE.OP` - 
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
* `ISNULL.OP` - 
* `ISLOGICAL.OP` - 
* `ISINTEGER.OP` - 
* `ISDOUBLE.OP` - 
* `ISCOMPLEX.OP` - 
* `ISCHARACTER.OP` - 
* `ISSYMBOL.OP` - 
* `ISOBJECT.OP` - 
* `ISNUMERIC.OP` - 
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
* `DUP2ND.OP` - 
* `SWITCH.OP` - 
* `RETURNJMP.OP` - 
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
* `DOTCALL.OP` - 
* `COLON.OP` - 
* `SEQALONG.OP` - 
* `SEQLEN.OP` - 
