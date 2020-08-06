# Basics

One of the benefits of using R packages, is that help files can provide useful guidance on function arguments, and details about the steps or assumptions of the function.

This is standard fare for any R user:
```
library(ggplot2)
help(geom_point)
```

As a developer, we generate these help files by using a handy package called [Roxygen2](https://roxygen2.r-lib.org/articles/roxygen2.html), which lets us put all the documentation in specially formatted comments right above the associated function in .R files.

Example:
```
#' @title Add
#'
#' @description Add together two numbers
#'
#' @param x \[`numeric(1)`\] \cr A number
#' @param y \[`numeric(1)`\] \cr A number
#'
#' @return The sum of \code{x} and \code{y}
#'
#' @examples
#' add(1, 1)
#' add(10, 1)
#'
#' @export
add <- function(x, y) {
  x + y
}
```

Once you've saved this file with the Roxygen header, you can use the `devtools::document()` function to build `.Rd` files which are automatically saved to the `man` folder in your package structure. Then, preview the documentation by doing `?function_name` or `help(function_name)`.

Each `@` in the header is called a tag. Go [here](https://roxygen2.r-lib.org/articles/rd.html) to learn more about which tags exist.

# Tips and best practices

## Order of tags in function headers

We suggest to include all tags in the order they appear in rendered help pages, followed by...
```
@import
@export
@rdname
```
as appropriate.

## Indentation in function blocks

```
#' @description example description extending over multiple
#'   lines. This is option 1: start description after tag
#'   and indent next line by two spaces.
 
#' @description
#' Example description extending over multiple lines. This is
#' option 2: start description on new line after tag. In this
#' case there's no need to indent by two spaces on new lines.
```

## Other tips

- Use `@inheritParams` tag to copy arguments from one function to another. Reduces duplicated @param tags.
- When referencing function arguments in documentation use backticks to format like code. `example_arg`.
- When referencing possible function argument values use single quotes. 'example_arg_value'.
- When combining the function arguments and their values do something like '`col_stem`_start'.
- When defining argument provide the input type (see formatting in addition example above).