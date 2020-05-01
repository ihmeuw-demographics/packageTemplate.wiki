All [ihmeuw-demographics](https://github.com/ihmeuw-demographics) R packages are set up with the same basic structure to ensure consistency and adherence to the best R package development practices. 

Listed here are the steps that were taken to create this package template.

## General steps

1. Created a new repository on github and cloned locally.

```
git clone https://github.com/ihmeuw-demographics/NEW_REPO.git
cd NEW_REPO
```

2. Opened an Rstudio session and created the base R package. This automatically opened a new Rstudio session for this R project.

```
usethis::create_package(path = "PATH_TO/NEW_REPO")
```

3. Updated .gitignore by adding "R", "Windows", and "macOS" templates from
[gitignore.io](http://gitignore.io/).

4. Set up a testing framework with [testthat](https://testthat.r-lib.org/).

```
usethis::use_testthat()

# add temporary placeholder test
usethis::use_test(name = "placeholder")
```
5. Set up package to include vignettes.

```
# add temporary placeholder vignette
usethis::use_vignette(name = "placeholder")
```

6. Created a [pkgdown](https://pkgdown.r-lib.org/) site.

```
usethis::use_pkgdown()
```

7. Added spellcheck of documentation and vignettes during `R CMD check`

```
usethis::use_spell_check()
```

8. Added test coverage reports

```
usethis::use_coverage()
```

9. Added [github action workflows](https://help.github.com/en/actions) to build 
the pkgdown site, test coverage and run `R CMD check`.

```
usethis::use_github_action(name = "pkgdown")
usethis::use_github_action(name = "test-coverage")
usethis::use_github_action(name = "check-standard")
```

10. Modified DESCRIPTION file Title, Description, and url.

11. Updated README.md with badges for R build status and Codecov test coverage, and basic information about package installation and getting help.

```
<!-- badges: start -->
[![R build status](https://github.com/ihmeuw-demographics/packageTemplate/workflows/R-CMD-check/badge.svg)](https://github.com/ihmeuw-demographics/packageTemplate/actions)
[![Codecov test coverage](https://codecov.io/gh/ihmeuw-demographics/packageTemplate/branch/master/graph/badge.svg)](https://codecov.io/gh/ihmeuw-demographics/package_template?branch=master)
<!-- badges: end -->
```

12. Created package documentation `R/packageTemplate.R`

## ihmeuw-demographics specific steps

1. Updated license

```
usethis::use_gpl3_license(name = "Institute for Health Metrics and Evaluation")
```

2. Added data.table dependency to be used in packages

```
usethis::use_data_table()

# also added `utils::globalVariables()` call to remove notes when checking the package
```