# Introduction

When we test a hypothesis using the frequentist approach, we typically say that the test was significant, if *p* < .05. Yet, if we test the same hypothesis multiple times, 5% if these tests will produce significant results per chance. As an example: You hypothesise that Neuroticism is negatively correlated with overall well-being. You assess the former using the NEO-PI-R and the later via the WH=-5 self-report questionnaire. If you now correlate the six Neuroticism facts with the WHO-5 total score, you need to correct for multiple testing because you test the same hypothesis six times (for each facet). 

## Bonferroni correction

The most often (and most often inappropriately) used method to correct for multiple testing is the Bonferroni method:

**&alpha;' = 0.05/*k***

where *k* is the number of tests performed on the same hypothesis. This method is very conservative (i.e., tends to over-correct) because it requires that the test performed are independent from each other. In the case of the Neuroticism facets, this is clearly not the case, because they naturally correlate. So what correction would be more appropriate in this case?

## Matrix spectral decomposition

The best way in such a case is to determine the number of independent variables in your data set via so-called *matrix spectral decomposition*. This method resembles *Principal Components Analysis (PCA)*. To determine the number of independent variables constituting your correlation matrix (of, in this example, the six Neuroticism facets plus the WHO-5 scale), you can use the [`mspd`](https://github.com/alex-strobel/DPP-LabManual/blob/main/Functions/mspd.R) function:

```
mspd <- function(corr.mat) {
  # corr.mat is a correlation matrix
  V    = nrow(corr.mat)
  EV   = eigen(corr.mat)$values
  Veff = 1 + (V - 1) * (1 - (var(EV) / V))
  return(Veff)
}
```