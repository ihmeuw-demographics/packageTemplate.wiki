# Details

Go [here](http://r-pkgs.had.co.nz/) for external introductory information on R package creation and structure.

# Basics

An R package has the following structure:

- `.Rproj` : R project file. Open the R project in Rstudio to enter a workspace for editing your package. For more information on R projects go [here](https://support.rstudio.com/hc/en-us/articles/200526207-Using-Projects).
- `R` : where R code goes for the functions in your package.
- `man` : where `.Rd` documentation files go -- these files are what is rendered into standard R help pages for your package. See documentation section of this wiki for more.
- `tests` : where tests live. See tests section of this wiki for more.
- `vignettes` : where `.Rmd` markdown files live for package vignettes.
- `inst` : installed files. Not used frequently. For more details, go [here](http://r-pkgs.had.co.nz/inst.html).
- `data` : for `.rds` data files if you've included example data in your package.
- `data-raw` : for code that generates `.rds` data files if you've included example data in your package.
- `.github` : github actions.
- `.Rbuildignore` : which files should be ignored when the package is built?
- `.gitignore` : which files should be ignored by git?
- `DESCRIPTION` : describes the package, authors, and package dependencies.
- `LICENSE.md` : package license.
- `NAMESPACE` : lists which packages or functions are imported or exported when the package is loaded into a workspace.
- `README.md` : serves as a landing site for people who visit the package on github.
- `_pkgdown.yml` : sets formatting, structure, and contents for `pkgdown` site.
- `codecov.yml` : code for testing coverage badge -- should not need to modify.