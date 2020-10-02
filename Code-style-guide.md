# General

The [tidyverse style guide](https://style.tidyverse.org/) is a good default for all code styling.

Some things to highlight from this are:

## Spacing
```
# Good
x[, 1]

# Bad
x[,1]
x[ ,1]
x[ , 1]
```

## Long lines

Limit code to 80 characters per line in general, and use wrapping like this for functions calls:

```
# Good
do_something_very_complicated(
  something = "that",
  requires = many,
  arguments = "some of which may be long"
)

# Bad
do_something_very_complicated("that", requires, many, arguments,
                              "some of which may be long"
                              )
```

See the vignettes section below for an exception to long lines in markdown documents.

## Internal structure

Use commented lines of `-` to break up your file into chunks. In Rstudio, `ctrl` + `shift` + `r` can be used to create a new section like this.

```
# Section -----------------------------------------------------------------
```

# Assertions

Assertions should be used to check that input arguments fit expected criteria.

The [assertthat](https://cran.r-project.org/web/packages/assertthat/assertthat.pdf) package can be used for most checks. Example:

```
#' @title Add
#' @param x
#' @param y
add <- function(x, y) {

  assertthat::assert_that(
    is.numeric(x), is.numeric(y),
    length(x) == 1, length(y) == 1,
    msg = "Both `x` and `y` need to be numbers of length 1.
  )

  return(x + y)
}
```

Use the [assertable](https://cran.r-project.org/web/packages/assertable/index.html) package for checks associated with `data.table`s, like checking for particular column names.

# Function names

For `ihmeuw-demographics` packages, use this guide for standardization of function names:

**`agg_*`** for aggregation functions

**`scale_*`** for scaling functions

**`gen_*`** for functions that append a new column to a data.table

**`*_to_*`** for functions that calculate conversions between one metric and another in vector form

# Helper functions

When a single step is shared across multiple functions in a package, or is repeated multiple times within a single function, it is best practice to write a small helper function to perform that task. The helper function may not need to be exported from the package with the `@export` Roxygen tag if it is specific to the package.

[`demUtils::assert_is_unique_dt`](https://github.com/ihmeuw-demographics/demUtils/blob/master/R/assert_is_unique_dt.R) is an example of a exported function and [`demCore::determine_age_int()`](https://github.com/ihmeuw-demographics/demCore/blob/master/R/survivorship_ratio.R#L319) is an example of a non-exported function.

# Data formatting

Data is always expected to be in "long" format with variables describing each unique row in the dataset.

Categorical variables
* Divide data into discrete categories
* Examples: location, sex, race, income groupings, year

Numeric interval variables
* Divide data into numeric intervals. There are additional expectations we have about these variables like the intervals should be contiguous, non-overlapping and/or start or end at a certain value.
* Requires two columns to describe each interval, columns should be suffixed with "_start" and "_end" respectively.
* Examples: age_start and age_end, year_start and year_end.

# Using other R packages

It can be useful to use other packages (like `ggplot2` or `assertable`) in our packages and sometimes we use our own demographics packages inside other demographics packages (like `demUtils` in `demCore`).

Normally people are used to loading R packages like `library(package_name)` or accessing specific functions by using `package_name::function_name()`. In R packages you should mainly use `package_name::function_name()`, and make sure the package is added to dependencies in the DESCRIPTION file of the package.

For remote dependencies (packages not on CRAN), follow this example in the DESCRIPTION file:
```
Imports:
  demUtils
Remotes:
  ihmeuw-demographics/demUtils
```

# Using `data.table` in R packages

Columns of `data.table`s used in R functions must be specified in a `R/globals.R` file in order to pass R CMD checks. [Here's](https://github.com/ihmeuw-demographics/demCore/blob/master/R/00_globals.R) an example from `demCore`.

# Vignettes

## Long lines

In vignettes and other markdown documents our recommended practice is to include only one sentence on each line rather than restricting to 80 characters per line. This makes it easier to maintain and see differences because spacing won't need to change with each change to the content.

```
# Good
This is sentence 1 of the first paragraph.
This is sentence 2 of the first paragraph.

This is sentence 1 of the second paragraph.
This is sentence 2 of the second paragraph.


# Bad
This is sentence 1 of the first paragraph. This is sentence 2 
of the first paragraph.

This is sentence 1 of the second paragraph. This is sentence 2 
of the second paragraph.
```

## Creating a new vignette

Use the `usethis::use_vignette` function to create new vignettes in R packages.

For example `usethis::use_vignette("how-to-do-stuff", "How to do stuff")` creates a file in `vignettes/how-to-do-stuff.Rmd` that looks like this:

````
---
title: "How to do stuff"
output: rmarkdown::html_vignette
vignette: >
  %\VignetteIndexEntry{How to do stuff}
  %\VignetteEngine{knitr::rmarkdown}
  %\VignetteEncoding{UTF-8}
---

```{r, include = FALSE}
knitr::opts_chunk$set(
  collapse = TRUE,
  comment = "#>"
)
```

```{r setup}
library(packageTemplate)
```

````