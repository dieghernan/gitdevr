# gitdevr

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
[`pkgdown::build_site()`](https://pkgdown.r-lib.org/reference/build_site.html).

    _pkgdown.yml

``` yaml
template:
  bootstrap: 5
  package: gitdevr
```

Important

Do not use `default_assets: false` with this template. **gitdevr**
relies on **pkgdown** assets and templates.

We recommend adding the following line to your `DESCRIPTION`:

    DESCRIPTION

``` R
Config/Needs/website: dieghernan/gitdevr
```

With this entry in `DESCRIPTION`, the
[`r-lib/actions/setup-r-dependencies`](https://github.com/r-lib/actions/tree/v2-branch/setup-r-dependencies)
action installs **gitdevr** when you set `needs: website`.
