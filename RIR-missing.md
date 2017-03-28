What are these? Not in insns.h, compiles when removed...

```
inline static BC lti();
inline static BC eqi();
inline static BC pushi(uint32_t);
inline static BC push_argi();
inline static BC dupi();
```

***

`.Internal`

***

Relops `>` `<=` `>=` `==` `!=`: added bytecodes: `gt_`, `le_`, `ge_`, `eq_`, `ne_`

***

Unary `+` and `-`: added bc `uplus_` and `uminus_`

***

`&` `|`

Added bc `not_` for `!`

***

`math1`

***

`:` `seq_along` `seq_len`

***

`switch`
