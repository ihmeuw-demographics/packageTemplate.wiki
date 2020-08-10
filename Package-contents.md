It is recommended that colleagues new to developing R packages skim the [R packages](http://r-pkgs.had.co.nz/) book by Hadley Wickham. The `ihmeuw-demographics` R packages generally follow the structure and style described in the book.

# Basics

A quick review of the files and folders included in `ihmeuw-demographics` R packages is described below:

- `.Rproj` : R project file.
- `R` : where R code goes for the functions in your package.
- `man` : where `.Rd` documentation files go -- these files are what is rendered into standard R help pages for your package, you should not edit manually. See documentation section of this wiki for more.
- `tests` : where tests live. See tests section of this wiki for more.
- `vignettes` : where `.Rmd` markdown files live for package vignettes.
- `inst` : installed files. Not used frequently. For more details, go [here](http://r-pkgs.had.co.nz/inst.html).
- `data` : for `.rds` data files if you've included example data in your package.
- `data-raw` : for code that generates `.rds` data files if you've included example data in your package.
- `.github` : where [github action](https://docs.github.com/en/actions) files go.
- `.Rbuildignore` : which files should be ignored when the package is built?
- `.gitignore` : which files should be ignored by git?
- `DESCRIPTION` : describes the package, authors, and package dependencies.
- `LICENSE.md` : package license.
- `NAMESPACE` : lists which packages or functions are imported or exported when the package is loaded into a workspace. This file is automatically updated by `devtools::document()` and should not be edited manually.
- `README.md` : serves as a landing page for people who visit the package on github.
- `_pkgdown.yml` : sets formatting, structure, and contents for the `pkgdown` site.
- `codecov.yml` : code for testing coverage badge -- should not need to modify.