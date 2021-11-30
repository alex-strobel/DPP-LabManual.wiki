We always cite the software we use for data analysis for at least two reasons:

- **Reproducibility.** When others want to reproduce our analyses, they need to know which software and software version we used for data analysis. If using R, this includes also the R packages you employed including their version. This may not always ensure reproducibility (see [R package `renv` and ](https://github.com/alex-strobel/DPP-LabManual/wiki/R-package-renv)), but at least gives a hint on why someone failed to reproduce our results.
- **Giving credit.** Software developers invest a lot of time in the development and maintenance of their software. Especially when using open software such as R and certain R packages, it is just matter of respect for the authors an R package to cite them.
    
The former point 
 
An example from a manuscript I wrote in 2019:
  
"We used _RStudio_ (version 1.1.463; RStudio Team, 2016) with _R_ (version 3.5.2; R Core
Team, 2018) for statistical analyses, with the main analyses carried out using the packages _psych_
(version 1.8.12; Revelle, 2018) and _lavaan_ (version 0.6.5; Rosseel, 2012), see Supplementary
Methods for all packages employed." 

The respective references would look like this:

- R Core Team. (2018). _R: A language and environment for statistical computing._ Vienna, Austria: R Foundation for Statistical Computing. Retrieved from https://www.R-project.org/
- Revelle, W. (2018). _Psych: Procedures for psychological, psychometric, and personality research._ Evanston, Illinois: Northwestern University. Retrieved from https://CRAN.R-project.org/package=psych
- Rosseel, Y. (2012). lavaan: An R package for structural equation modeling. _Journal of Statistical Software, 48_(2), 1–36. Retrieved from http://www.jstatsoft.org/v48/i02/
- RStudio Team. (2016). _RStudio: Integrated development environment for R._ Boston, MA: RStudio, Inc. Retrieved from http://www.rstudio.com/