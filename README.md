

<!-- README.md is generated from README.qmd. Please edit that file -->

# gitdevr <a href="https://dieghernan.github.io/gitdevr/"><img src="man/figures/logo.png" alt="gitdevr home page" align="right" height="139"/></a>

<!-- badges: start -->

[![R-CMD-check](https://github.com/dieghernan/gitdevr/actions/workflows/check-simple.yaml/badge.svg)](https://github.com/dieghernan/gitdevr/actions/workflows/check-simple.yaml)
[![Project Status: Concept – Minimal or no implementation has been done
yet, or the repository is only intended to be a limited example, demo or
proof-of-concept.](https://www.repostatus.org/badges/latest/concept.svg)](https://www.repostatus.org/#concept)

<!-- badges: end -->

## Overview

**gitdevr** provides a custom [**pkgdown**](https://pkgdown.r-lib.org)
template based on the [**GitDev**
skin](https://dieghernan.github.io/chulapa/skins/gitdev) provided with
the [**Chulapa**](https://dieghernan.github.io/chulapa/) **Jekyll**
theme.

See a preview of the template at
<https://dieghernan.github.io/gitdevr/>.

## Installation

You can install the development version of **gitdevr** by running:

``` r
pak::pak("dieghernan/gitdevr")
```

Alternatively, you can install **gitdevr** from
[**r-universe**](https://dieghernan.r-universe.dev/gitdevr):

``` r
# Install gitdevr in R:
install.packages(
  "gitdevr",
  repos = c(
    "https://dieghernan.r-universe.dev",
    "https://cloud.r-project.org"
  )
)
```

## Usage

After installing **gitdevr**, add the following `template` settings to
your `_pkgdown.yml` file. Then build your site with
`pkgdown::build_site()`.

``` yaml
template:
  bootstrap: 5
  package: gitdevr
```

> [!IMPORTANT]
>
> Do not use `default_assets: false` with this template. **gitdevr**
> relies on **pkgdown** assets and templates.

We recommend adding the following line to your `DESCRIPTION`:

    Config/Needs/website: dieghernan/gitdevr

With this entry in `DESCRIPTION`, the
[`r-lib/actions/setup-r-dependencies`](https://github.com/r-lib/actions/tree/v2-branch/setup-r-dependencies)
action installs **gitdevr** when you set `needs: website`.
