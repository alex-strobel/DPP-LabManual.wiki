`BayesFactor` allows you to perform Bayesian statistics on many types of tests such as correlation analysis, *t*-tests, ANOVA, or multiple regression. You can both calculate Bayes factors (BF10, i.e., how probable are the data given that the alternative hypothesis is true) and posterior estimates of the effect size, for details see 

```
?BayesFactor
``` 

Here is an example for correlations:

```
library(BayesFactor)

# simulate some data
set.seed(242)
x = rnorm(256)
y = 0.3 * x + rnorm(256)

# get BF10 for correlation
BF10 = correlationBF(x, y)

# get estimate for posterior
posterior = correlationBF(x, y, posterior = T, iterations = 100000)

# get median and 95% confidence interval for rho
rho = quantile(posterior[, 1], c(.025,.5, .975))

# plot
plot(density(posterior[, 1]), main = "Posterior distribution", xlab = "Correlation", las = 1)
lines(rho[c(1,3)], rep(0,2), lwd = 1.5)
points(rho[2], 0, pch = 19)
text(max(axTicks(1)), max(axTicks(2)), paste0("BF10 = ", round(as.vector(BF10))))
```

In this example, we achieve a correlation somewhat below .30 (.28 to be precise), and have a BF10 = 8935. That is, the data are about 9000 times more probable when assuming there is a correlation than when assuming there is none. 

A crucial issue in Bayesian statistics is the adequate choice of the prior distribution, i.e., what we assume that is the case. 
