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

Results:
- vanilla: 3.736, 3.726, 3.763
- gnur: 3.75925, 3.74425, 3.756
- rir: 3.7205, 3.7285, 3.704
- rir threaded: 3.67875, 3.6995, 3.696
- rir register: 3.6645, 3.71875, 3.71725 (sometimes 3.55 ?!!?!!)

***
