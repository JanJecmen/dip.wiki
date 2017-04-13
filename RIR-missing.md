```
func	type		rir							gnur

~		special		call_						callspecial
<<-		special		call_						setvar2
[		special		subset1_					...
				but if obj -> dispatch_ 2 promises
[[		special		extract1_					...
				obj -> same
[<-		special		subassign_					...
				obj -> same
[[<-		special		subassign2_					...
				obj -> same
@		special		call_						callspecial
$		special		call_						dollar
$<-		special		call_stack_					startassign dollargets endassign
@<-		special		call_stack_					startassign setter_call endassign
switch		special		call_						switch

|		builtin		static_call_stack_				or
:		builtin		static_call_stack_				colon
&		builtin		static_call_stack_				and
%*%		builtin		static_call_stack_				callbuiltin
```

***

`.Internal`

***

`math1`

***

`:` `seq_along` `seq_len`

***

`switch`
