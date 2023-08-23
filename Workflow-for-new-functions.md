To add new function to the `ihmeuw-demographics` packages, a developer should follow these steps:
 
0. Create a git feature branch for your additions
1. Open the `.Rproj` file to enter a Rstudio workspace for editing the package. For more information on R projects go [here](https://support.rstudio.com/hc/en-us/articles/200526207-Using-Projects).
2. Create a new `.R` file in the `R` directory
3. Write out your function with complete [documentation](https://github.com/ihmeuw-demographics/packageTemplate/wiki/Editing-documentation) and according to our [style guide](https://github.com/ihmeuw-demographics/packageTemplate/wiki/Code-style-guide).
4. Create and run [tests](https://github.com/ihmeuw-demographics/packageTemplate/wiki/Creating-tests), debug as needed.
5. Optional: create a [vignette](http://r-pkgs.had.co.nz/vignettes.html) to describe your function (or related functions), when you would use it, and some context or examples.
6. Knit the documentation (`devtools::document()`).
7. Check the package (`devtools::check()` or `Build > Check Package`).
    - Goal: 0 errors, 0 warnings, 0 notes
    - The [package check](http://r-pkgs.had.co.nz/check.html#:~:text=R%20CMD%20check%20is%20the,%2B%20Shift%20%2B%20E%20in%20RStudio.) includes all tests, including testing that function examples work, spell-check, formatting, and more
8. Submit a pull request on [github](http://r-pkgs.had.co.nz/git.html).
    - Get at least 1 approval, and repeat any of the above steps as appropriate.
9. Merge your PR into the master branch. This will trigger the github action checks and evaluation of test coverage. The pkgdown site will also be automatically updated.

~~10. Propagate changes to `docker-base` and/or `docker-internal`.~~
