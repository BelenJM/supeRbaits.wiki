_supeRbaits_ is a R-package, which means that you need to have R installed in your computer. For more information about how to install R, you can find more information [here](https://www.r-project.org/). 

With R installed in your computer, you can now install _supeRbaits_. To do this, first install the _remotes_ package to allow installing the package from GitHub repository:
```
install.packages("remotes", repos = "http://cran.us.r-project.org")
library("remotes")
```

Install and load _supeRbaits_ by the following command:
```
# install and load supeRbaits from the GitHub repo
install_github("BelenJM/supeRbaits")
library(supeRbaits)
```

If everything is ok, when you load supeRbaits, the following message appears:
```
> library(supeRbaits)
Welcome to supeRbaits!
```