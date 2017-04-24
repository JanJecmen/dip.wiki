***
Microbenchmark:
```
f <- function() {
    n = 1000L
    for (y in 0:(n-1)) {
        c <- 2 * 0:(n-1) / n - 1.5 + 1i * (2 * y / n - 1)
        z <- rep(0+0i, n)
        i <- 0L
        while (i < 100) {
            z <- z * z + c
            i <- i + 1L
        }
    }
}
t <- c()
for (x in 1:10) t <- c(t, system.time(f())[[3]])
mean(t)
```

Results:
- vanilla: 
- gnur: 
- rir: 
- rir indirect threading: 
- rir register kw: 



***
