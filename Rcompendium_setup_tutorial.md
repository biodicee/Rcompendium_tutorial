# RCompendium tutorial


Welcome to the tutorial on building your own RCompendium :smile:

# I - Initial setup

## 1 - Initilize your environment and Git

You will need to follow a few steps to setup your environment and your
git. You will also need to create a GitHub account if you don’t have one
yet.  
You can follow the “Configuration” part (at least git/GitHub account) of
the instructions to set up your environment:
[Configuration](https://frbcesab.github.io/rsetup/chapters/reproducible-research.html)

# II - Create a new RCompendium

Create a new Positron project: New Folder from Template \> R Project

- Choose a name for your project (without punctuation), e.g., practice
- Select the location where the new project will be created
- Do not initialize git
- Click Next
- Verify that the latest version is selected
- Do not initialize renv
- Click Create

First, create a .R file called “setup.R”. This file will be used to
write the command to create the RCompendium.

Second, run these commands in the “setup.R” file to create the
RCompendium:

``` r
file.create(".here") #locate all future files

utils::file.edit(here::here("README.md")) #README file

rcompendium::add_description() #Description file
rcompendium::add_license(license = "GPL-2") #Add a license
rcompendium::add_compendium(compendium = c("data", "analyses", "R", "figures", "outputs"))
utils::file.edit(here::here("make.R")) #Add a make.R
```

“data” : store your data  
“analyses” : store your analysis scripts  
“R” : store your functions (and only you functions !)  
“figures” : store your figures  
“outputs” : store your other outputs (tables, results, etc.)  

Note that the folders added here by add_compendium are the most basics
folders you can create. Feel free to add other later on using th same
function.

# III - Load your project

To use your now setup RCompendium, you need to setup your make.r file.
This file will be used to load all the packages and functions you will
need for your project.

Three necessary functions :

``` r
rdeps::add_deps()
```

…will execute the scripts and looks for all packages used in the project
and add them to the DESCRIPTION file.  
Packages called as library() or require() will be added to the Depends
field of the DESCRIPTION file  
Packages called as :: or ::: will be added to the Imports field of the
DESCRIPTION file

Note : If you need to list some packages in the Imports field, you can
add library(package you want to call) in the setup.R file (for example
library(ggplot2)).

``` r
# 
devtools::install_deps(upgrade="never")
```

…will install packages listed in the DESCRIPTION file.  
add_deps() and install_deps() are not always necessary if no new
packages have been added to the project.

``` r
devtools::load_all()
```

…will load all the functions and packages.  
Each time you open your project to work, you can just run the load_all()
function.

And there you go ! No more struggles with setwd() or packages, you now
have a functionnal RCompendium to work with, enjoy :smile:

# IV - Git

First, check that git is correctly setup :

``` r
gert::git_config_global()
```

Then, initialize Git in your project

In the Terminal, run :

``` bash
git init
```

If you use Positron, you can instead click on the “Git” tab, then click
on “Initialize Git Repository” and follow all the steps.  
You can follow these small exercises to get you acquainted to using git
in your project :  
[Tuto 1](https://rdatatoolbox.github.io/chapters/ex-git-1.html)  
[Tuto 1](https://rdatatoolbox.github.io/chapters/ex-git-2.html)
