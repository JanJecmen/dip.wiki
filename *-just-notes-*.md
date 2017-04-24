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

***

Aliases for running `R`s
```
alias rir='pushd ~/Documents/fork-rir/build && R_ENABLE_JIT=2 ../tools/R --vanilla && popd'
alias gnur='pushd ~/Documents/fork-rir/external/custom-r/bin && R_ENABLE_JIT=2 ./R --vanilla && popd'
alias vanilla='pushd ~/Documents/fork-rir/external/custom-r/bin && R_ENABLE_JIT=0 ./R --vanilla && popd'
```
