- const args promises
- for loop sequence
  - extract length once (for `test_bounds_`)
  - special case for compact int sequences
- loop contexts stack
- superassign
- `.Internal`, `.Call`, `math1`, base `.Internal`s
- `$`
- compiler environments, then get rid of `guard_fun_`s
- change interpreter loop - replace function calls by just labels etc.
- constant folding


***

- non-local break a next: priklad

```
function () {
    while (T) {
         f(if (a) break else 25)
    }
}
```


