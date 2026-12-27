

<!-- README.md is generated from README.qmd. Please edit that file -->

# ggsegSchaefer <img src='man/figures/logo.png' align="right" height="138.5" />

<!-- badges: start -->

[![R-CMD-check](https://github.com/ggsegverse/ggsegSchaefer/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ggsegverse/ggsegSchaefer/actions/workflows/R-CMD-check.yaml)
[![r-universe](https://ggsegverse.r-universe.dev/badges/ggsegSchaefer.png)](https://ggsegverse.r-universe.dev/ggsegSchaefer)
<!-- badges: end -->

This package contains the Schaefer cortical atlas for the ggsegverse.
Includes both the 7-network and 17-network parcellations at resolutions
from 100 to 1000 parcels.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r
options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegSchaefer")
```

You can install this package from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("ggsegverse/ggsegSchaefer")
```

## Schaefer 7-network (400 parcels)

``` r
library(ggseg)
library(ggseg.formats)
library(ggsegSchaefer)

plot(schaefer7_400())
```

<img src="man/figures/README-schaefer7-400-1.png"
style="width:100.0%" />

## Schaefer 17-network (400 parcels)

``` r
plot(schaefer17_400())
```

<img src="man/figures/README-schaefer17-400-1.png"
style="width:100.0%" />

## Data source

Schaefer A, Kong R, Gordon EM, Laumann TO, Zuo XN, Holmes AJ, Eickhoff
SB, & Yeo BTT (2018). Local-global parcellation of the human cerebral
cortex from intrinsic functional connectivity MRI. *Cerebral Cortex*,
28(9), 3095-3114.
