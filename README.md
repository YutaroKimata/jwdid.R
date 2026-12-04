# jwdid-R

An unofficial R implementation of Stata's
[jwdid](https://github.com/friosavila/stpackages/tree/738defceb5413face7051754b259c82798c67e52/jwdid),
estimated with [fixest](https://lrberge.github.io/fixest/).

## Install

```r
install.packages("remotes")
remotes::install_github("YutaroKimata/jwdid-R")
```

## Gravity example

```r
library(jwdid.r)

fit <- jwdid(
  yvar = trade,
  ivar = exporter^importer,
  tvar = year,
  gvar = first_year,
  fevar = ~ exporter^year + importer^year,
  never = TRUE,
  data = gravity
)
```

`jwdid()` estimates staggered difference-in-differences models by PPML,
allowing treatment effects to differ across cohorts and periods. The
example uses the simulated `gravity` panel, with never-treated country
pairs as controls and country-pair, exporter-year, and importer-year fixed
effects.

## Aggregated effects

```r
att <- estat(fit, "simple")
print(att)

es <- estat(fit, "event")
plot(es)
```

`estat()` averages effects over treated observations overall, by cohort,
period, event time or cohort-period, on the log scale, with clustered
delta-method standard errors. The example reports the overall average
treatment effect and plots the event study.

See `?jwdid` and `?estat` for additional options.

[MIT license](LICENSE.md).
