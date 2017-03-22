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

`>` `<=` `>=` `==` `!=`

Added bytecodes: `gt_`, `le_`, `ge_`, `eq_`, `ne_`

For now, copy-paste code for their implementation in our interpreter... maybe factor out to a function?


***

`&` `|` `!`

***

`math1`

***

`:` `seq_along` `seq_len`

***

`switch`
