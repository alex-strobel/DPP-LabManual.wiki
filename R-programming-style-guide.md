[Alexander Strobel](alexander.strobel@tu-dresden.de)<br>
Faculty of Psychology, TU Dresden

2022-12-01

---


We use the [tidyverse style guide](https://style.tidyverse.org/index.html) for R programming. Every team member is expected to adhere to this style guide as often as possible, as this will greatly facilitate collaboration on code and code review. It is recommended to use [RStudio's R Diagnostics](https://support.rstudio.com/hc/en-us/articles/205753617-Code-Diagnostics) (best to turn on all options). Then, RStudio will display small diagnostics symbols next to the line number that inform you about style such as `expected whitespace around '=' operator`. Sometimes it might be a bit tedious to put whitespaces around operators, because it is so much easier to code ...

```
b=boxplot(df,boxwex=.5,staplewex=NA,lty=1,lwd=1.5,outpch=19,outcex=.8,outcol=8)
```

instead of adhering to the tidyverse style guide and write ...

```
b = boxplot(
  df,
  boxwex = .5,
  staplewex = NA,
  lwd = 1.5,
  outpch = 19,
  outcex = .8,
  outcol = 8
)
```

Yet, one can write code just as in the first example above and then hit `Cmd+Shift+A` (Mac) or `Strg+Shift+A` (Windows), and the code will be reformatted as shown in the second example. RStudio uses [Headley Wickham's style guide](http://adv-r.had.co.nz/Style.html), but this guide is very similar to that of the tidyverse (it's the same author). 