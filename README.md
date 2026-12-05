# jwdid.R

Staggered difference-in-differences for gravity models of trade. The
package estimates the extended two-way fixed effects model of Wooldridge
(2023) by Poisson pseudo-maximum likelihood, which lets treatment effects
differ across cohorts and periods. Specifications can include the
country-pair, exporter-time and importer-time fixed effects of structural
gravity.

It is an independent R implementation of the PPML estimator of Stata's
[jwdid](https://github.com/friosavila/stpackages/tree/738defceb5413face7051754b259c82798c67e52/jwdid),
estimated with [fixest](https://lrberge.github.io/fixest/), and its tests
compare the estimates and standard errors with Stata's.

## Install

```r
install.packages("jwdid", repos = c("https://yutarokimata.r-universe.dev", "https://cloud.r-project.org"))
```

Development version from GitHub:

```r
# install.packages("remotes")
remotes::install_github("YutaroKimata/jwdid.R")
```

## Gravity example

```r
library(jwdid)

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

`jwdid()` fits the model with one coefficient for each cohort-period cell.
The example uses the simulated `gravity` panel, with never-treated country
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

## Reference

Wooldridge, J. M. (2023). Simple approaches to nonlinear
difference-in-differences with panel data. *The Econometrics Journal*,
26(3), C31–C66. <https://doi.org/10.1093/ectj/utad016>

[MIT license](LICENSE.md).
