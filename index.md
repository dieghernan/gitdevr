# gitdevr

## Overview

**gitdevr** provides a custom [**pkgdown**](https://pkgdown.r-lib.org)
template based on the [**GitDev**
skin](https://dieghernan.github.io/chulapa/skins/gitdev) provided with
the [**Chulapa**](https://dieghernan.github.io/chulapa/) **Jekyll**
theme.

This site uses **gitdevr**. Try switching between light and dark modes
in the navigation bar to see how the template adapts.

## Features

- **Light and dark modes.** Code blocks use the GitHub palette in light
  mode and One Dark in dark mode.
- **Brand colors.** The template uses **brand.yml** settings to
  coordinate colors across navigation menus, links and callouts.
- **Quarto styles.** Callout icons follow the site theme and brand
  colors.
- **Accessibility.** Keyboard focus is visible, links in text are
  underlined and animations respect reduced motion preferences.

## Examples

- Compare [code
  blocks](https://dieghernan.github.io/gitdevr/articles/test/code.md)
  with [rendered
  output](https://dieghernan.github.io/gitdevr/articles/test/rendering.md).
- Explore [Quarto
  features](https://dieghernan.github.io/gitdevr/articles/test/quarto-features.md),
  including callouts, diagrams and equations.
- Try a [Leaflet
  map](https://dieghernan.github.io/gitdevr/articles/test/leaflet.md) or
  an [interactive
  table](https://dieghernan.github.io/gitdevr/articles/test/reactable.md).

[Browse all
articles](https://dieghernan.github.io/gitdevr/articles/index.md) for
more examples.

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

### Deployment

To install **gitdevr** when building your site with **GitHub Actions**,
add this line to your package’s `DESCRIPTION`:

    DESCRIPTION

``` R
Config/Needs/website: dieghernan/gitdevr
```

With this entry in `DESCRIPTION`, the
[`r-lib/actions/setup-r-dependencies`](https://github.com/r-lib/actions/tree/v2-branch/setup-r-dependencies)
action installs **gitdevr** when you set `needs: website`.
