# Introduction

At AG.DPP, it is most of the time mandatory that you perform power calculations in any study that leaves the lab. Ideally, we use such analyses to determine sample size *a priori*. Sometimes, however, we have to rely in convenience samples and can calculate power only *post hoc*. Both approaches are appropriate, but must be named as such. In the former case, we would state in our manuscript:

> Sample size was determined *a priori* based on a meta-analytically derived effect size for the effect of interest of *r* = .28. With a power of 1-&beta; = .80 and an &alpha; = .05, the required sample size was *N* = 97 as determined using the R package [`pwr`](https://github.com/alex-strobel/DPP-LabManual/wiki/R-package-pwr).

In the later case, we would write something like:

> For our online survey, we set out to collect as many participants as possible within a time window of one month. We eventually had complete datasets on *N* = 348. WIth this sample size, we were able to detect correlations of *r* ≥ .15 at a power of 1-&beta; = .80 and an &alpha; = .05.  

If the literature tells you what effect size to expect, this effect size is most likely inflated due to publication bias. Evidence from replication research (e.g., [Open Science Collaboration, 2015](https://doi.org/10.1126/science.aac4716)) suggests that even replicable effects are about half of the size as those originally reported. It may thus be wise to divide the effect size you found in the literature by two. This may be too conservative if you ground your power calculation on meta-analytically derived effect sizes and use that estimate for your power analysis. Yet, also [meta-analyses suffer from publication bias](https://github.com/alex-strobel/DPP-LabManual/blob/main/Manuals/Meta-Analysis/Meta_Analysis.md#assessing-publication-bias) and may overestimate effect sizes. Thus, it is perhaps a good idea to use the lower bound of the confidence interval of the effect size in question as estimate for your power analysis. Calculate the required sample size with a desired power of at least 80% and a significance level that accounts for possible [multiple testing](https://github.com/alex-strobel/DPP-LabManual/wiki/Correction-for-multiple-testing).

If you have no idea what effect size to expect, Cohen‘s classification most likely will not reflect the typical effect sizes in your area of research. If there are no established guidelines (such as those of [Gignac & Szodorai, 2016](http://dx.doi.org/10.1016/j.paid.2016.06.069), for individual differences research), assume a correlation of *r* = .20 (or any derivative such as an explained variance of .04, see [Fraley & Vazire, 2014](https://doi.org/10.1371/journal.pone.0109019)). A small to medium effect is more likely than a large one.

The software used for power analysis makes no difference. Yet, [G\*Power](https://www.psychologie.hhu.de/arbeitsgruppen/allgemeine-psychologie-und-arbeitspsychologie/gpower) is more powerful than other software such as jamovi or the [R package `pwr`](https://github.com/alex-strobel/DPP-LabManual/wiki/R-package-pwr) under R. If there is no power analysis software for your specific effect size, run simulations.

For details on power analysis, see the following presentation:

- [Power Analyses](https://github.com/alex-strobel/DPP-LabManual/blob/main/Manuals/Workflow_research_projects/Ressources/PowerAnalyses/DPP_LM_PowerAnalyses.pdf)

   