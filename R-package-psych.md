The `psych` package is highly recommended for almost every purpose one can imagine in individual differences research. It comes with a lot of very useful functions, a few of which will be highlighted here.

# describeBy

Consider you have some data.frame with the continuous variable *X* and the dichotomous variable *group*. You want to have descriptives for *X* grouped by *group*. Here is the R code for achieving this:

```
# set seed for reproducible results
set.seed(242)

# generate data.frame with some continuous variable "X" and some dichotomous variable "group" 
df <- data.frame(X = rnorm(100), group = rep(0:1,50)) 

# load psych package
library(psych)

round(describeBy(df$X, group = df$group, mat = TRUE), 2)
```

This will give you the following output:

```
    item group1 vars  n       mean        sd     median    trimmed       mad       min      max    range       skew   kurtosis        se
X11    1      0    1 50 -0.1428919 0.9418498 -0.2234637 -0.1214808 0.9369305 -2.360981 2.126402 4.487383 -0.1215498 -0.2916319 0.1331977
X12    2      1    1 50 -0.2204230 0.9321934 -0.4040389 -0.2456682 0.8360715 -2.295117 1.900494 4.195611  0.2387270 -0.3427044 0.1318321
```
