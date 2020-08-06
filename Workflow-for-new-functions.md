0. Create a feature branch for your additions
1. Create a new `.R` file in the `R` directory
2. Write out your function with complete [documentation](https://github.com/ihmeuw-demographics/packageTemplate/wiki/Editing-documentation) and according to our [style guide]()
3. Create and run [tests](https://github.com/ihmeuw-demographics/packageTemplate/wiki/Creating-tests), debug as needed
4. Optional: create a [vignette](http://r-pkgs.had.co.nz/vignettes.html) to describe your function, when you would use it, and some context or examples
5. Knit the documentation (`devtools::document()`)
6. Check the package (`Build > Check Package`)
7. Submit a pull request on [github](http://r-pkgs.had.co.nz/git.html)
8. Merge your PR into the master branch. This will trigger the github action checks and evaluation of test coverage. The pkgdown site will also be automatically updated.
9. Propagate changes to `docker-base` and/or `docker-internal`.
10. Differences in development locally (package dependencies) vs in container
