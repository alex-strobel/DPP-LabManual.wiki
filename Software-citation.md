We always cite the software we use for data analysis for at least two reasons:

- **Reproducibility.** When others want to reproduce our analyses, they need to know which software and software version we used for data analysis. If using R, this includes also the R packages you employed including their version. This may not always ensure reproducibility (but see [R package `renv`](https://github.com/alex-strobel/DPP-LabManual/wiki/R-package-renv)), but at least gives a hint on why someone failed to reproduce our results.
- **Giving credit.** Software developers invest a lot of time in the development and maintenance of their software. Especially when using open software such as [R and RStudio](https://github.com/alex-strobel/DPP-LabManual/wiki/R-and-RStudio) or certain [R packages](https://github.com/alex-strobel/DPP-LabManual/wiki/Recommended-R-packages), it is just matter of respect for the authors an R package to cite them.

# Citing R, RStudio and R packages

To get the appropriate citation for R and RStudio, we type on the command line:

```
# R
citation()
# RStudio
rstudioapi::versionInfo()$citation
```

The nice thing here is that this will also return the respective BibTeX entry for use in our [R Markdown](https://github.com/alex-strobel/DPP-LabManual/wiki/R-Markdown) or [LaTeX](https://github.com/alex-strobel/DPP-LabManual/wiki/LaTeX) documents. Yet, this does not give us the respective version numbers. We can retrieve them via:

```
# R
R.Version()
# RStudio
RStudio.Version()
```

For a given R package, say, `lavaan`, we type:

```
citation("lavaan")
packageVersion("lavaan")
```

Yet, if we use a large number of R packages, citing them all might blow our Methods section and perhaps our word limit. In this case, we can first try to limit the packages we use and/or report only the really essential ones in the text and list the remaining packages (that we may have used only for one special procedure) in the supplement. For most if not all research reports, we will have a supplement anyway. As an example, here's a sentence from a manuscript I wrote in 2019:
  
"We used *RStudio* (version 1.1.463; RStudio Team, 2016) with *R* (version 3.5.2; R Core Team, 2018) for statistical analyses, with the main analyses carried out using the packages *psych* (version 1.8.12; Revelle, 2018) and *lavaan* (version 0.6.5; Rosseel, 2012), see Supplementary Methods for all packages employed." 

The respective references would look like this:

- R Core Team. (2018). *R: A language and environment for statistical computing.* Vienna, Austria: R Foundation for Statistical Computing. Retrieved from https://www.R-project.org/
- Revelle, W. (2018). *Psych: Procedures for psychological, psychometric, and personality research.* Evanston, Illinois: Northwestern University. Retrieved from https://CRAN.R-project.org/package=psych
- Rosseel, Y. (2012). lavaan: An R package for structural equation modeling. *Journal of Statistical Software, 48*(2), 1–36. Retrieved from http://www.jstatsoft.org/v48/i02/
- RStudio Team. (2016). *RStudio: Integrated development environment for R.* Boston, MA: RStudio, Inc. Retrieved from http://www.rstudio.com/

# Citing other software

For other, especially commercial software bundles, you cite the software including its version as well as the company including its location. Here a few examples of commercial software commonly used in our lab, incl. their citations as suggested by the developers:

<!-- 
pls someone add examples of how to provide this information in the text and how the reference would look like 
--> 

- BrainVision Analyzer
> In text: BrainVision Analyzer, Version 2.2.0, Brain Products GmbH, Gilching, Germany
> In the reference section: BrainVision Analyzer (Version 2.2.0) [Software]. (2019). Gilching, Germany: Brain Products GmbH.
- BrainVision Recorder
> In text: BrainVision Recorder, Version 1.23.0001, Brain Products GmbH, Gilching, Germany
> In the reference section: BrainVision Recorder (Version 1.23.0001) [Software]. (2020). Gilching, Germany: Brain Products GmbH.
- jamovi
> In the reference section: The jamovi project (2021). jamovi (Version 1.6) [Computer Software]. Retrieved from https://www.jamovi.org.
- JASP
> In the reference section: JASP Team (2021). JASP (Version 0.16) [Computer software].
- MATLAB
> In the reference section: MATLAB. (2018). 9.7.0.1190202 (R2019b). Natick, Massachusetts: The MathWorks Inc.
- SPSS
> In the reference section: IBM Corp. Released 2020. IBM SPSS Statistics for Windows, Version 27.0. Armonk, NY: IBM Corp.

Not to forget MATLAB plugins such as:

- EEGLAB
> Delorme, A. & Makeig, S. EEGLAB: An open source toolbox for analysis of single-trial EEG dynamics including independent component analysis. J. Neurosci. Methods 134, 9–21 (2004).
- SPM