***
Microbenchmark:
```
f <- function() {
    n = 1200L
    for (y in 0:(n-1)) {
        c <- 2 * 0:(n-1) / n - 1.5 + 1i * (2 * y / n - 1)
        z <- rep(0+0i, n)
        i <- 0L
        while (i < 200) {
            z <- z * z + c
            i <- i + 1L
        }
    }
}
t <- c()
for (x in 1:4) t <- c(t, system.time(f())[[3]])
mean(t)
```

- measurements inconclusive: rir somewhere between vanilla and gnur
- seems best to let gcc allocate registers
  - https://gcc.gnu.org/onlinedocs/gcc/Local-Register-Variables.html#Local-Register-Variables - r12, r13
  - only register keyword: hard to tell if it does anything, sometimes looks like it does, but at the same time increases variance?
  - 50-100 ms differences between consecutive executions of gnur, rir, two gnur's etc....

***
