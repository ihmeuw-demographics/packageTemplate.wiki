# Stan

[Stan](https://mc-stan.org/) is a commonly used Bayesian statistical inference software that is robust and very well documented. We can use the `rstan` R package in our demographics R packages.

Add Stan infrastructure to an already existing package
```
rstantools::use_rstan()
```

This should print out a message to add some lines to the NAMESPACE. But since we use Roxygen to update our NAMESPACE we instead can add the imports to the overall package documentation. 

Add these lines to `packageTemplate/R/packageTemplate.R`
```
#' @import Rcpp
#' @import methods
#' @importFrom rstan sampling
#' @useDynLib popMethods, .registration = TRUE
```

Now we can add stan models to `packageTemplate/inst/stan/`. These stan models are compiled every time they are modified and we run `devtools::load_all()`. 

For example we can add `packageTemplate/inst/stan/stanmodel1.stan`. The compiled models can then be accessed via the `stanmodels` object like 

```
rstan::sampling(object = stanmodels$stanmodel1, ...)
```

# TMB