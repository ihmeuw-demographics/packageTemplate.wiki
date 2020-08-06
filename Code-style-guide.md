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

### Internal structure

Use commented lines of `-` to break up your file into chunks. In Rstudio, `ctrl` + `shift` + `r` can be used to create a new section like this.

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

# Helper functions

# Data formatting

# Equations

# Using `data.table` in R packages