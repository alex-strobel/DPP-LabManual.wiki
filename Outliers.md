# Introduction

We will often have to deal with data sets that contain participants that in some measure or another exhibit values that we consider as outliers or extreme values. And here begins the confusion, as, e.g., SPSS marks values as outliers (with a circle) if they are &plusmn; 1.5 * the interquartile range (IQR) below or above the box (i.e., the 25th or the 75th quantile), while it marks (with a +) as extreme values such cases that are &plusmn; 3.0 * the IQR. Other sources <!-- add reference, see Michael Höfler's talks in the issue --> define outliers as individuals that come from a different population, while extreme values are from individuals coming from the same population as the remainder of the participants of our study. Statistically, we cannot distinguish between the former and the latter, even though the SPSS plots seem suggests that. So how to define some participant or participant's measurement as outlier/extreme value?

# Outliers vs. extreme values

Because we cannot know whether values that are more extreme than that of others in our sample come from individuals of the same or a different population, we – for the time being until we know better - will not distinguish between outliers and extreme values. We will simply call all extreme values *outliers*.

# A priori definition of outliers

Ideally, we have some means to define improbable values of some measurement as outliers. In, e.g., reaction time (RT) based research, RTs faster than, e.g., 100-200 ms are improbable. Still, the exact limits for what is improbably fast will always be subject to discussion. If you have an extended time for a decision of, e.g., to accept or reject an offer in an Ultimatum Game, an RT of around 100 ms is not as improbable as in a setting that requires continuous responses within a short time frame, such as in an oddball task. In the former setting, participants may have had 2000 ms to deliberate and then, upon prompted to act, may have locked in their responses quite fast, because they decided to do so way ahead of the prompt and simply had their already implemented motor program to be executed, so RTs of < 100 ms cannot considered as outliers. In the latter setting, participants cannot anticipate whether an oddball would be presented, no motor program can be send to the moron cortex to be ready to be executed, and RTs < 100 ms are rather improbable. So, the lower bound of which RTs to denote as improbable will always depend on your paradigm and will need to be discussed. Importantly, in any case, these discussions should be take place ahead of gathering the data.

The upper bound of improbable values, at least for RT-based research, is easier to define. Most of the time, we will have some response deadline, e.g., 1000 ms. In this case, all responses made after 999 ms will be recorded as outliers. This approach is also not undisputed because we may have simply set our response deadline too tightly. Still, as is was predefined, we cannot fall back to some other criterion (and therefore should not record any RT later than the response deadline, so that we are not tempted to extend the deadline on empirical grounds, except for pilot studies).

In questionnaire- or test-based research, there are no such a priori upper and lower bounds. For tests, we could maybe assume that, e.g.,  a standardized IQ score of < 70 (i.e., - 2 standard deviations below the mean) would be rather improbable when examine psychology students. But what about a standardized IQ score of  > 130 (i.e., + 2 standard deviations above the mean)? And what about participants that scored at the extremes of some personality questionnaire? Would it be improbable that someone scores at the absolute lower level of Neuroticism?

# A posteriori definition of outliers

In such cases, we may want to refer to some deviation measure that informs us whether someone scored, e.g., &plusmn; 2 or 3 standard deviations from the mean of the respective sample (or &plusmn; 1.5 or 3 IQR from the boxes of a boxplot). Still, this would only be valid for the univariate case, and if you exclude someone who scores extremely on some variable, then there may be another one or two participants who after exclusion of this case score extremely based on a new range of deviation from some central tendency. So exclusion of participants based on univariate outliers should be avoided in any case unless their values are improbable by plain sight (e.g., age = 146 or -13). Rather, as we most often will run tests that rely on multivariate (and not univariate) normality anyway, we could exclude multivariate outliers. If we want to do so (and it will remain to be discussed whether we should), we should run our test of multivariate normality not based on the total of variables in the dataset, but only on the variables we enter into some statistical procedure. If we have the dependent variable Y and want to run a regression analysis with X1 to 5 as predictors and the another one with X6 to X10 as predictors, we do a Mardia test for deviation from multivariate normality via twice via `psych::mardia(data.frame(Y, X1, X2, X3, X4, X5))` and `psych::mardia(data.frame(Y, X6, X7, X8, X9, X10))`. Depending of the results, we may want to exclude cases from the former analysis (more on how to decide on exclusion below), but not from the latter. But still, such an exclusion of multivariate outliers may be done arbitrarily, so if we think, we must exclude outliers, we proceed as follows.

# Excluding multivariate outliers "properly"

We exclude them based on Mahalanobis distances. What exactly that means will most certainly be subject of another wiki entry, but for now, it is safe to say that this is the most appropriate way of excluding multivariate outliers (reference missing). The following function will help to do so:

```
outliers <- function(df, threshold = .001) {
  m = psych::mardia(df, plot = FALSE)
  p = 1 - pchisq(m$d^2, df = ncol(df))
  o = which(p < threshold)
  return(list(mardia = m, D.square = m$d^2, p.values = p, outliers = o))
}
```

This - not only poorly, but not at all documented - function first calculates the Mahalanobis distances (`m`). Then, for the the squared distances `m$d^2`, it calculates p-values  (`p`) based on a &chi;<sup>2</sup>-distribution with as many degrees of freedom as there are variables under study (`ncol(df)`) and compares them against a given threshold, which is per default &alpha; = .001, which means a rather stringent criterion to exclude outliers (given in vector `o`). One may want to use more liberal thresholds such as &alpha; = .01 or &alpha; = .05, which results in more "outliers" to be identified as such, but then you may loose a considerable number of participants. In any case, *we define your threshold for outlier exclusion in advance*.

# Not excluding outliers "properly"

Or do not even exclude outliers at all, because given the degrees of freedom you have to do so and all the other imponderables outlined above, doing so may be a source of bias. If you do not exclude outliers, there are two ways of doing so "properly" (and by setting the *properly* in quotes, it is meant that this is not the only and universally agreed-upon way to do so, just the way I/we recently often did it and were happy with it). 

## Use robust statistics

If there are outliers, the assumptions of standard statistical tests may be violated, limiting the validity of their results. Consider the following example: You have a majority population where two variables X and Y are positively correlated and a minority population where the same variables are negatively correlated and where X happens to have a higher mean. You draw a sample of *N* = 100 participants, and *n* = 90 of them belong to the majority population, while *n* = 10 come from the minority population 