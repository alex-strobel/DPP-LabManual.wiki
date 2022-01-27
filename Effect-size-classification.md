At AG.DPP, the effect sizes of interest are most often correlations *r*, sometimes also explained variance (partial) &eta;<sup>2</sup>, and even less often Cohen's *d*. To classify effect sizes, researchers often refer to Cohen's guidelines given in Cohen (1988). This has been criticised in recent years, and efforts have been made to provide empirically informed classification schemes, mainly based on the percentiles of correlations (and in some instances also Cohen's *d*) that can be found in meta-analyses in subdisciplines of psychology. Table 1 provides a (non-exhaustive) list of such studies. 

**Table 1.** Classification of correlations according to different sources

| Source | Field | Type | small | medium | large  |
| :----- | :---: | :--: | :---: | :----: | :----: |
| Cohen (1988)| statistics | notional | .10-.30 | .30-.50| > .50|
| Hemphill (2003)| treatment/therapy | empirical | < .20 | .20-.30 | > .30|
| Bosco et al. (2015) | applied psychology | empirical | < .09 | .09-.26 | > .26 |
| Gignac & Szodorai (2016) | individual differences | empirical | .10-.20 | .20-.30 | > .30 |
| Brydges (2019) | gerontology | empirical | .12 | .20 | .32 |
| Funder & Ozer (2019) | general | integrative | .10 | .20 | .30 |
| Lovakov & Agadullina (2021) | social psychology | empirical | .12 | .24 | .41 |
| Feng et al. (2021) | imaging | empirical | .13 | .29 | .48 |

The study by Feng et al. (2021) deserves particular mention. Examining 821 effect sizes from 120 imaging studies that investigated correlations between brain activation and affective symptoms, they observed the 25th, 50th, and 75th quantiles of the correlations being .13, .29, and .48 (see Table 1). When significant effects were contrasted with insignificant ones, the respective correlations were .37, .47, and .61 for significant results as compared to .07, .15, and .24 for insignificant results. This shows quite nicely that in fields with notoriously small sample sizes (e.g., *N* ~ 20-30 for imaging studies, Szucs & Ioannidis, 2017), effect sizes appear to be larger than in fields with larger sample sizes (e.g., *N* ~ 100 for social and personality psychology, Fraley & Vazire, 2014), which may simply reflect publication bias, as the figures from the insignificant (yet in this case at least published) effects in Feng et al. (2021) nicely illustrate.

Given this evidence, we at AG.DPP use the thresholds **.10**, **.20**, and **.30** to classify correlations as **small**, **medium**, and **large**, and cite Gignac and Szodorai (2016) as reference because they derive their classification from studies from individual differences research. Table 2 gives the sample sizes needed to detect correlations of this size with 80%, 90%, and 95% power (analyses done with the [`pwr` package](https://github.com/alex-strobel/DPP-LabManual/wiki/R-package-pwr) and the code given below).

```
library(pwr)

rs = c(.10, .20, .30)
ps = c(.80, .90, .95)

n_needed = NULL
for (i in 1:3) {
  for (j in 1:3) {
    n_needed = c(n_needed, ceiling(pwr.r.test(r = rs[i], power = ps[j])$n))  
  }
}

n_needed = matrix(n_needed, ncol = 3, dimnames = list(ps, rs))
```

**Table 2.** Sample sizes needed to detect small, medium, and large correlations

| Power |  .10  |  .20  |  .30  |
| :---: | :---: | :---: | :---: |
|  80%  |  782  |  194  |   85  |
|  90%  | 1046  |  258  |  112  | 
|  95%  | 1293  |  319  |  138  |

Expressed in terms of Cohen's *d* and explained variance, these figures would roughly translate into a *d* of .20, .40, and .60 and an explained variance (but not necessarily a partial &eta;<sup>2</sup>) of .01, .04, and .09.

**References**

> Cohen, J. (1988). *Statistical power analysis for the behavioral sciences* (2nd ed.). Hillside, NJ: Lawrence Erlbaum Associates.<br>
> Gignac, G. E., & Szodorai, E. T. (2016). Effect size guidelines for individual differences researchers. *Personality and Individual Differences, 102*, 74–78.
> ...