# ggsegChen

This package contains dataset for plotting the Chen thickness and areal
cortical atlas with ggseg.

Chen CH, Gutierrez ED, Thompson W, Panizzon MS, Jernigan TL, Eyler LT, …
& Dale AM (2012). Hierarchical genetic organization of human cortical
surface area. *Science*, 335(6076), 1634-1636.

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r

options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegChen")
```

You can install this package from [GitHub](https://github.com/) with:

``` r

# install.packages("pak")
pak::pak("ggsegverse/ggsegChen")
```

## Areal atlas

``` r

library(ggseg)
library(ggseg.formats)
library(ggsegChen)

plot(chenAr())
```

![](reference/figures/README-chenAr-1.png)

## Thickness atlas

``` r

plot(chenTh())
```

![](reference/figures/README-chenTh-1.png)

## Data source

Chen CH, Gutierrez ED, Thompson W, Panizzon MS, Jernigan TL, Eyler LT, …
& Dale AM (2012). Hierarchical genetic organization of human cortical
surface area. *Science*, 335(6076), 1634-1636.
