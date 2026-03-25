# Installation instructions for the R package *glatos*


#### - First, install the R package *remotes* (if you haven't already)

   ``` r
   install.packages("remotes")
   ```


#### - Then, use the *remotes* function *install_github* to install the package and it's dependencies

- For the latest release version (0.9.5<sup>[1](#footnote1)</sup>; aka "pretty-fragrant-rye"):

    ``` r
    library(remotes) # for install_github
    install_github('ocean-tracking-network/glatos', build_vignettes = TRUE)
    ```

    To access vignettes:
 
    ``` r
    browseVignettes("glatos")
    ```

- For the previous release version (0.8.1; aka "very-refreshing-lemonade"):

    ``` r
    library(remotes) # for install_github
    install_github('ocean-tracking-network/glatos', ref = "v0.8.1", build_vignettes = TRUE)
    ```

- Note that v0.2.0 and later are _**not compatible**_ with the previous version (v. 0.1.3). For this **very early** version (v0.1.3):

    ``` r   
    # install_url("https://github.com/ocean-tracking-network/glatos/archive/refs/tags/v0.1.3.zip")
    ```  

<a name="footnote1">1</a>: v0.2.x ('three-meat-pizza') is the companion to the **GLATOS R Workshop Manual V 2.0** (March 1, 2018, Ann Arbor, Michigan).



------------------------------------------------
### Frequently Asked Questions

1. _I get the following warning when I try to install the glatos package:
**Warning in install.packages :
  package ‘glatos’ is not available for this version of R**
What version of R is compatible with glatos?_

      The glatos package is compatible with all versions of R >= 3.5.0. This message is deceiving because what it really means is that there is no package called "glatos" on CRAN. Follow the instructions above to install the package from the source repository on OTN GitHub.

2. _I get the following error when I follow instructions above:
**Installation failed: Timeout was reached: Connection timed out after 10000 milliseconds**
How can I install the package?_

      A firewall may be preventing R from downloading the zip file. As a work-around, you can manually download the source code zip file, then install it using _devtools::install_, as described [here](manual-installation).