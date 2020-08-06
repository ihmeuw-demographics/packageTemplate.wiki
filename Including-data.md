It can be really useful to include example data in packages. It allows users to immediately have a dataset that is formatted to work with the package functions. It can also be a good way to distribute topic specific data. For example the [UN WPP results](https://rdrr.io/cran/wpp2019/).

Code to **generate data files** is saved in the `data-raw` directory. At the end of this code, `usethis::use_data` is used to save a `.rda` file to the `data` directory. Then, data can be loaded into your workspace with `data()`.

You can include **documentation** on the dataset in a similar way to how you [document](https://github.com/ihmeuw-demographics/packageTemplate/wiki/Editing-documentation) a R function.

See Hadley's R packages book for [more details](http://r-pkgs.had.co.nz/data.html).