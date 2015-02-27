RCloud can be extended in three different ways:
 - new user interface features on the client side
 - new kinds of notebook content that integrate R and JavaScript functionality
 - new cell languages on the server side

The basic mechanism for each of these kinds of extensions is the same: the R package.  An RCloud extension, therefore, is just an R package which expects to be run in the RCloud environment, and the RCloud environment spans a process running on a server and a web browser running on a client.

## R Packages

Here is a basic introduction to the features of R packages which you will need for creating an RCloud extension.  General (and comprehensive) information on creating R packages [can be found on CRAN](http://cran.r-project.org/doc/manuals/r-release/R-exts.html).

An R package is directory of files in a particular structure which 