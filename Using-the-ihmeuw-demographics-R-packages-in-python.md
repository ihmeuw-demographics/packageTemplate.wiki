For ihmeuw-demographics python code we recommend downloading inputs and using the R packages in actual R code as much as possible. But sometimes it can be useful to be able to use the R packages from python.

The [rpy2](https://rpy2.github.io/doc/latest/html/index.html) python package is included in the [docker containers](https://github.com/ihmeuw-demographics/docker-base) and is the tool we use to be able to use R from python.

This example code shows how to 
1. import the demInternal R package.
2. call demInternal functions that don't return anything.
3. call demInternal functions that return R data.frames that can be converted into pandas data.frames.

```
import os
import pandas as pd
import rpy2.robjects as ro

# import the demInternal package
from rpy2.robjects.packages import importr
demInternal = ro.packages.importr('demInternal')

# example using function that doesn't return anything
demInternal.send_slack_message("test", channel = "@{}".format(os.getenv("USER")), icon = ":scream:", botname = "TESTbot")

# example using function that returns a R data.frame that can be converted to a 
# pandas data.frame
# from https://rpy2.github.io/doc/latest/html/pandas.html
from rpy2.robjects import pandas2ri
location_hierarchy = demInternal.get_locations()
with ro.conversion.localconverter(ro.default_converter + ro.pandas2ri.converter):
  location_hierarchy = ro.conversion.rpy2py(location_hierarchy)
print(location_hierarchy)
```