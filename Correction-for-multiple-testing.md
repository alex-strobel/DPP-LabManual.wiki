# Introduction

When we test a hypothesis using the frequentist approach, we typically say that the test was significant, if *p* < .05. Yet, if we test the same hypothesis multiple times, 5% if these tests will produce significant results per chance. As an example: You hypothesise that Neuroticism is negatively correlated with overall well-being. You assess the former using the NEO-PI-R and the later via the WH0-5 self-report questionnaire. If you now correlate the six Neuroticism facts with the WHO-5 total score, you need to correct for multiple testing because you test the same hypothesis six times (for each facet). 

## Bonferroni correction

The most often (and most often inappropriately) used method to correct for multiple testing is the Bonferroni method:

**&alpha;' = 0.05/*k***

where *k* is the number of tests performed on the same hypothesis. This method is very conservative (i.e., tends to over-correct) because it requires that the test performed are independent from each other. In the case of the Neuroticism facets, this is clearly not the case, because they naturally correlate. So what correction would be more appropriate in this case?

## Matrix spectral decomposition

The best way in such a case is to determine the number of independent variables in your data set via so-called *matrix spectral decomposition*. This method was proposed by [Nyholt (2004)](https://doi.org/10.1086/383251) in the context of molecular genetic association studies and resembles *Principal Components Analysis (PCA)*. To determine the number of independent variables constituting your correlation matrix, you can use the [`mspd`](https://github.com/alex-strobel/DPP-LabManual/blob/main/Functions/mspd.R) function:

```
mspd <- function(corr.mat) {
  # corr.mat is a correlation matrix
  V    = nrow(corr.mat)
  EV   = eigen(corr.mat)$values
  Veff = 1 + (V - 1) * (1 - (var(EV) / V))
  return(Veff)
}
```

In our example, the six Neuroticism facets plus the WHO-5 scale would correlate to about *r* = .50. After having sourced the [`randcorr`](https://github.com/alex-strobel/DPP-LabManual/blob/main/Functions/randcorr.R) function, we employ the `mspd` function above to determine how many independent variables underlie our correlation matrix.

```
set.seed(242)
df = randcorr(.5,256,6)
mspd(cor(df))
```

This give us 4.73 as Bonferroni-correction factor (instead of 6), the resulting adjusted &alpha;-level would be .01 (instead of .008) which can make a difference. Yet, while I believe that this method is the most straightforward, it is not that common in other fields as molecular genetics. Therefore, you would need to describe the method and its advantages, but still you might leave the impression that you employed some odd correction method where more common methods might have been used.

## Holm correction

The `corr.test` function of the *psych* package per default gives you Holm-corrected *p*-values, and for a reason: With the so-called *Bonferroni-Holm correction*, you sort the *p*-values from the lowest to the highest. If the lowest *p*-value survives the Bonferroni-corrected level (in our example &alpha;' = .05/6 ~ .008), the next higher *p*-value is evaluated via &alpha;' = .05/5 = .01, and if it survives that threshold, the next higher *p*-value is evaluated via &alpha;' = .05/4 = .0125 and so on. That way, you progressively become more liberal in evaluating your *p*-values.

## FDR correction

This method aims to control the **F**alse **D**iscovery **R**ate. Similarly to the *Holm* method, the *p*-values are sorted in ascending order ... <!-- could someone pls add some explanation here? -->

## Other correction methods

The `p.adjust` function of the base R *stats* package provides you with a number of common methods to correct for multiple testing. Unfortunately, the help-page of this function isn't helpful at all when it comes to understand how these methods work and how they differ. Yet, you might want to see this as a learning opportunity to find out by yourself ...

## Suggested correction method

Occam's razor suggests that among several explanations for a phenomenon, the simpler one is most likely true. Transposing this principle to multiple testing, I suggest that the simpler one is most likely the most appropriate. While I am really fond of the *matrix spectral decomposition* method because it made sense for most of my correction for multiple testing issues in the past, I acknowledge that it does not come as a simple method that can easily be explained. Hence, if you already have a lot to explain in your *Statistical analysis* section, *matrix spectral decomposition* might not the correction method to go for. Depending on the audience you want to address, you may want to choose the *Holm* method for correlational research and alike and the *FDR* method for neuroscientific research.

