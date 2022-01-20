## Installing the R-package
_supeRbaits_ is an R-package, which means that you need to have _R_ installed in your computer. For more information about how to install _R_, you can find more information [here](https://www.r-project.org/). 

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

If everything has been installed correctly, when you load _supeRbaits_, the following message appears:
```
> library(supeRbaits)
Welcome to supeRbaits!
```

## Installing the _blast+_ software to use _blast_baits()_

The second function of _supeRbaits_ is _blast_baits()_, which allows the user to blast the baits against the reference (or other database). If you want to use this function, you first need to have the _blast+_ software installed in your laptop/system. To do this, you need to install the software from [here](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/.).

* If you are using Linux, you can follow [these steps](https://www.ncbi.nlm.nih.gov/books/NBK569861/#intro_Installation.RedHat_Linux); if you have super user rights, you can try:
```
sudo apt install ncbi-blast+
```

* For Windows, you need to make sure that R finds the executable. You do this by first locating the path to the executable "blastn" in your own system (e.g. C:/Program Files/NCBI/blast-2.12.0+/bin), and then include the path in R by using:
```
Sys.setenv(PATH = paste(Sys.getenv("PATH"), "C:/your/own/path", sep= .Platform$path.sep)) # remember to include your own path ;)
```

If the path is not correct, or blast+ is not correctly installed, _supeRbaits_ will notify you with the following message "_Error: Executable for makeblastdb not found! Please make sure that the software is correctly installed and, if necessary, path variables are set._" when trying to run _blast_baits()_.

