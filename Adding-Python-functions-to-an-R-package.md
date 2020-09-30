In some cases, Python packages include useful functions which do not have an adequate analog in R.

Hadley includes some documentation on including code from other languages in R packages: https://r-pkgs.org/inst.html#inst-other-langs

To write a Python function and include it within an R package:

1. Save the Python function to `/{package_repo}/inst/python/{function_name}.py`
2. Create a new R function in the package which will either use or be a wrapper for this Python function
3. Use the [`reticulate`](https://rstudio.github.io/reticulate/) package to load the python function within your R function:

```
reticulate::source_python(
  file = system.file("python/{function_name}.py", package = utils::packageName())
)
```
4. Now your R wrapper function can call this python function

For convention, name python functions `some_name_py` and the R wrapper `some_name`.