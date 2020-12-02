# Motivation

When writing code almost everyone does at least some bit of testing to make sure their code is working as intended. Frequently these tests are just done interactively or left as commented out code but Rstudio provides functionality to automatically run a bunch of tests at once.

# Important things to test

- The main purpose of the function works.
- The function catches common user mistakes and gives an appropriate error/warning.
- Previously caught bugs are not reintroduced in the future.

# Creating a test file

Use `usethis::use_test(name)` to generate a file `tests/testthat/test-name.R`. Often `name` here corresponds to the name of a function or a `.R` file within the `R` directory. This test `.R` file will be where you put tests that you want to run when the package is checked.

# Editing test files

In these test `.R` files, we group together expectations we have about how a function should behave.

So in the example below from [Hadley](http://r-pkgs.had.co.nz/tests.html) there are three tests that each contain three expectations.

```
library(stringr)
 
testthat::test_that("str_length is number of characters", {
  testthat::expect_equal(str_length("a"), 1)
  testthat::expect_equal(str_length("ab"), 2)
  testthat::expect_equal(str_length("abc"), 3)
})
 
testthat::test_that("str_length of factor is length of level", {
  testthat::expect_equal(str_length(factor("a")), 1)
  testthat::expect_equal(str_length(factor("ab")), 2)
  testthat::expect_equal(str_length(factor("abc")), 3)
})
 
testthat::test_that("str_length of missing is missing", {
  testthat::expect_equal(str_length(NA), NA_integer_)
  testthat::expect_equal(str_length(c(NA, 1)), c(NA, 1))
  testthat::expect_equal(str_length("NA"), 2)
})
```

Other useful expectations that are often used are:
- `expect_identical`
- `expect_equivalent` (can set tolerance or ignore attributes)
- `expect_error` (can use `msg` argument for regex matches on expected error message)
- `expect_warning`
- `expect_silent` (use if you expect a function to be successful and report not messages)

# Running tests

Once you are ready to run the tests you can use `devtools::test()`, or use the Rstudio user interface to `Build > Test Package`, to test the whole package. This runs all tests in the `tests` directory.

While you are developing new tests, it may also be helpful to run a single test, instead of testing the whole package. You can run bits of a test file interactively the same way you would with any R code.

# Documenting tests

For more complicated testing it can be helpful to include a brief description of the inputs, expected outputs, expected functionality, etc. so that reviewers and future developers can get a quick sense of each test case

```
# Aggregate categorical variable with varying interval id cols ------------

# Inputs:
# - males: 5-calendar-year interval and 5-year age groups
# - females: 1-calendar-year interval and 1-year age groups
# Output:
# - all sexes combined: 5 calendar-year interval and 5-year age groups
```

# More details

For external documentation with more details about testing, go [here](http://r-pkgs.had.co.nz/tests.html).