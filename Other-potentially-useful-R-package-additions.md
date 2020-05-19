# Statistical Modeling Packages

## Stan

[Stan](https://mc-stan.org/) is a commonly used Bayesian statistical inference software that is robust and very well documented. We can use the [rstan](http://mc-stan.org/rstan/) R package in our demographics R packages.

To add Stan infrastructure to an already existing package we can use the [rstantools package](https://mc-stan.org/rstantools/).

```
rstantools::use_rstan()
```

This should print out a message to add some lines to the NAMESPACE. But since we use Roxygen to update our NAMESPACE we instead can add the imports to one of the Roxygen documentation sections. 

```
#' @import Rcpp
#' @import methods
#' @importFrom rstan sampling
#' @useDynLib packageTemplate, .registration = TRUE
```

Now we can add stan models to `packageTemplate/inst/stan/`. These stan models are compiled every time they are modified and we run `devtools::load_all()`. 

For example we can add a stan model to `packageTemplate/inst/stan/stanmodel1.stan`. The compiled models can then be accessed via the `stanmodels` object like.

```
rstan::sampling(object = stanmodels$stanmodel1, ...)
```

When modifying the stan model files during package development you'll need to clear the compiled model objects prior to reloading the package.

```
pkgbuild::clean_dll()
devtools::load_all()
```

## TMB

[TMB](https://kaskr.github.io/adcomp/Introduction.html) is another statistical modeling software that is used in our demographics packages. It has a smaller userbase and less documentation compared to Stan but is really fast for models where the Laplace approximation is appropriate. 

To add TMB infrastructure to an already existing package we can use the [TMBtools package](https://github.com/mlysy/TMBtools). TMBtools is a really useful package that was recently developed to combine a bunch of best practices that were scattered around on different TMB github issues, stackoverflow etc.

```
TMBtools::use_tmb()
```

Similar to Stan this prints out a message to add some lines to the NAMESPACE but we'll use Roxygen again instead. TMB is kind of finicky in that it needs a separate compiled object from the Stan models (or anyother C++ code). So the nice thing about the `TMBtools` setup is it compiles all the TMB models into a separate object `packageTemplate_TMBExports` that needs to be loaded after the main compiled object `packageTemplate_TMBExports.so` which is why its recommended to use `rawNamespace` as shown below.

```
#' @rawNamespace useDynLib(packageTemplate, .registration = TRUE)
#' @rawNamespace useDynLib(packageTemplate_TMBExports)
```

The main TMB model file is located at `packageTemplate/src/TMB/packageTemplate_TMBexports.cpp` but with the `TMBtools` setup we don't actually need to touch this file ever as it gets automatically updated. All model definitions are actually put in header files in `packageTemplate/src/TMB/`. See the https://github.com/mlysy/TMBtools page for the details on this or our [ihmeuw-demographics/popMethods](https://github.com/ihmeuw-demographics/popMethods) package for example usage. This is a little different than normal TMB usage but is a really helpful way of organizing a package to use TMB models.

### Makevars file for Stan and/or TMB

The last thing to note is the [src/Makevars file](http://r-pkgs.had.co.nz/src.html#make) which for most R packages you don't actually need. Both `rstantools` and `TMBtools` add one that is just fine to use if you are using just one of Stan or TMB, but if you are using both than you need to edit the Makevars file by hand to combine them.

You can see the [ihmeuw-demographics/popMethods](https://github.com/ihmeuw-demographics/popMethods) one for an example.