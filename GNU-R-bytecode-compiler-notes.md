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

Inlining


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
* `INVISIBLE.OP` - do not display returned value
* `LDCONST.OP` - get constant from constant pool at given index and push to the stack; common consts use `LDNULL.OP`, `LDTRUE.OP`, `LDFALSE.OP`
* `GETVAR.OP` - get symbol from constant pool at given index, look up its bound value
* `DDVAL.OP` - ..1 ..2 ..n
* `SETVAR.OP` - 
* `GETFUN.OP` - 
* `GETGLOBFUN.OP` - 
* `GETSYMFUN.OP` - 
* `GETBUILTIN.OP` - 
* `GETINTLBUILTIN.OP` - 
* `CHECKFUN.OP` - 
* `MAKEPROM.OP` - 
* `DOMISSING.OP` - 
* `SETTAG.OP` - 
* `DODOTS.OP` - 
* `PUSHARG.OP` - 
* `PUSHCONSTARG.OP` - 
* `PUSHNULLARG.OP` - 
* `PUSHTRUEARG.OP` - 
* `PUSHFALSEARG.OP` - 
* `CALL.OP` - 
* `CALLBUILTIN.OP` - 
* `CALLSPECIAL.OP` - 
* `MAKECLOSURE.OP` - 
* `UMINUS.OP` - 
* `UPLUS.OP` - 
* `ADD.OP` - 
* `SUB.OP` - 
* `MUL.OP` - 
* `DIV.OP` - 
* `EXPT.OP` - 
* `SQRT.OP` - 
* `EXP.OP` - 
* `EQ.OP` - 
* `NE.OP` - 
* `LT.OP` - 
* `LE.OP` - 
* `GE.OP` - 
* `GT.OP` - 
* `AND.OP` - 
* `OR.OP` - 
* `NOT.OP` - 
* `DOTSERR.OP` - 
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
* `GETVAR_MISSOK.OP` - 
* `DDVAL_MISSOK.OP` - 
* `VISIBLE.OP` - 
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
* `LOG.OP` - 
* `LOGBASE.OP` - 
* `MATH1.OP` - 
* `DOTCALL.OP` - 
* `COLON.OP` - 
* `SEQALONG.OP` - 
* `SEQLEN.OP` - 
