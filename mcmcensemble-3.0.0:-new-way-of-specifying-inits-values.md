In previous mcmcensemble versions, the starting values of the various were
drawn from an uniform distribution whose bounds were determined by the values
of `lower.inits` and `upper.inits`.

In this new version, the user is in charge of providing a matrix (or a
data.frame) containing all the starting values for all the parameters for all 
the chains. If this increases somewhat the complexity of the package and the 
workload of the user, it has huge benefits that we will present now.


```r
library(mcmcensemble)
packageVersion("mcmcensemble")
```

```
## [1] '3.0.0'
```

## Sample from a non-uniform distribution

The main drawback from the previous behaviour is that it was not possible to 
sample the initial values from something else than a uniform distribution. You
can now do this. If we take the 'banana' example from the `README` and want to
start with values samples from a normal distribution centered on 0 with a 
standard deviation of 2, we do:


```r
## a log-pdf to sample from
p.log <- function(x) {
  B <- 0.03 # controls 'bananacity'
  -x[1]^2 / 200 - 1/2 * (x[2] + B * x[1]^2 - 100 * B)^2
}

## set options and starting point
n_walkers <- 10
unif_inits <- data.frame(
  "a" = rnorm(n_walkers, mean = 0, sd = 2),
  "b" = rnorm(n_walkers, mean = 0, sd = 1)
)

res <- MCMCEnsemble(p.log, inits = unif_inits,
                     max.iter = 5000, n.walkers = n_walkers,
                     method = "stretch", coda = TRUE)
```

```
## Using stretch move with 10 walkers.
```

```r
summary(res$samples)
```

```
## 
## Iterations = 1:500
## Thinning interval = 1 
## Number of chains = 10 
## Sample size per chain = 500 
## 
## 1. Empirical mean and standard deviation for each variable,
##    plus standard error of the mean:
## 
##      Mean    SD Naive SE Time-series SE
## a -1.7886 9.105  0.12876         1.0640
## b  0.4356 3.181  0.04499         0.3173
## 
## 2. Quantiles for each variable:
## 
##      2.5%    25%    50%   75%  97.5%
## a -17.800 -8.345 -2.173 4.392 16.445
## b  -7.698 -1.144  1.519 2.723  4.258
```

```r
plot(res$samples)
```

![plot of chunk unnamed-chunk-6](figure/unnamed-chunk-6-1.png)
It is also a good opportunity to set quasi-random starting values that maximimes
to exploration of the available space. One example of a such quasi-random
distribution is the [Owen-scrambled Sobol sequence](https://www.spacefillr.com/reference/generate_sobol_owen_set.html)
available in the [spacefillr](https://www.spacefillr.com/) package.


```r
n_walkers <- 10
sobol_inits <- setNames(
  spacefillr::generate_sobol_owen_set(n_walkers, dim = 2),
  c("a", "b")
)
res <- MCMCEnsemble(p.log, inits = sobol_inits,
                     max.iter = 5000, n.walkers = n_walkers,
                     method = "stretch", coda = TRUE)
```

```
## Using stretch move with 10 walkers.
```

```r
summary(res$samples)
```

```
## 
## Iterations = 1:500
## Thinning interval = 1 
## Number of chains = 10 
## Sample size per chain = 500 
## 
## 1. Empirical mean and standard deviation for each variable,
##    plus standard error of the mean:
## 
##          Mean    SD Naive SE Time-series SE
## para_1 1.2792 8.519  0.12047         0.9863
## para_2 0.7482 2.967  0.04196         0.2507
## 
## 2. Quantiles for each variable:
## 
##           2.5%     25%   50%   75%  97.5%
## para_1 -14.177 -5.2067 1.172 7.096 17.462
## para_2  -7.022 -0.6166 1.495 2.723  4.434
```

```r
plot(res$samples)
```

![plot of chunk unnamed-chunk-7](figure/unnamed-chunk-7-1.png)

## Re-start a chain from where it ended

Another new possibility thanks to this new behaviour in mcmcensemble 3.0.0 is
the option to restart a chain from where it ended. Let's use again the
'banana' example from the `README` but let's cut it short:


```r
## a log-pdf to sample from
p.log <- function(x) {
  B <- 0.03 # controls 'bananacity'
  -x[1]^2 / 200 - 1/2 * (x[2] + B * x[1]^2 - 100 * B)^2
}

## set options and starting point
n_walkers <- 10
unif_inits <- data.frame(
  "a" = runif(n_walkers, 0, 1),
  "b" = runif(n_walkers, 0, 1)
)

## use stretch move
short <- MCMCEnsemble(p.log, inits = unif_inits,
                      max.iter = 50, n.walkers = n_walkers,
                      method = "stretch", coda = TRUE)
```

```
## Using stretch move with 10 walkers.
```

```r
summary(short$samples)
```

```
## 
## Iterations = 1:5
## Thinning interval = 1 
## Number of chains = 10 
## Sample size per chain = 5 
## 
## 1. Empirical mean and standard deviation for each variable,
##    plus standard error of the mean:
## 
##     Mean     SD Naive SE Time-series SE
## a 0.6519 0.7003  0.09903        0.05428
## b 0.6866 0.5081  0.07185        0.04607
## 
## 2. Quantiles for each variable:
## 
##      2.5%    25%    50%    75% 97.5%
## a -0.7886 0.2214 0.7149 0.9828 2.319
## b  0.2267 0.3296 0.4908 0.8820 2.260
```

```r
plot(short$samples)
```

![plot of chunk unnamed-chunk-8](figure/unnamed-chunk-8-1.png)

You may notice that this example has a very low number of iteration. We may want
to let it run a little bit more. We can restart the chain from where it ended 
with:


```r
last_values <- do.call(rbind, lapply(short$samples, function(c) c[nrow(c), ]))

longer <- MCMCEnsemble(p.log, inits = last_values,
                       max.iter = 4950, n.walkers = n_walkers,
                       method = "stretch", coda = TRUE)
```

```
## Using stretch move with 10 walkers.
```

```r
# `final` is the concatenation of `short` and `longer`
# However, we need to remove the first element of `longer` since it's already
# present in `short`
final <- list(
  samples = coda::as.mcmc.list(lapply(seq_along(longer$samples), function(i) {
    coda::as.mcmc(rbind(short$samples[[i]], longer$samples[[i]][-1, ]))
  })),
  log.p = cbind(short$log.p, longer$log.p[, -1])
)

plot(final$samples)
```

![plot of chunk unnamed-chunk-9](figure/unnamed-chunk-9-1.png)
For non-coda outputs, here is the equivalent coda snippet:


```r
short <- MCMCEnsemble(p.log, inits = unif_inits,
                      max.iter = 50, n.walkers = n_walkers,
                      method = "stretch")
```

```
## Using stretch move with 10 walkers.
```

```r
last_values <- short$samples[, dim(short$samples)[2], ]

longer <- MCMCEnsemble(p.log, inits = last_values,
                       max.iter = 4950, n.walkers = n_walkers,
                       method = "stretch")
```

```
## Using stretch move with 10 walkers.
```

```r
# `final` is the concatenation of `short` and `longer`
# However, we need to remove the first element of `longer` since it's already
# present in `short`
final <- list(
  samples = array(unlist(lapply(seq_len(dim(longer$samples)[3]), function(i) {
    cbind(longer$samples[,, i], short$samples[,, i])
  })), dim = dim(short$samples) + c(0, dim(longer$samples)[2], 0)),
  log.p = cbind(short$log.p, longer$log.p[, -1])
)
```

## Migrating from mcmcensemble 2.X to mcmcensemble 3.X

