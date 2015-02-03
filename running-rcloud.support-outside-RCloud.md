To load the rcloud.support from the command line,

  1. run 
```
ROOT=`pwd` R 
```
to point R to the RCloud directory
  2. in R, run 
```
require(rcloud.support)
```
  3. 
```
rcloud.support:::configure.rcloud("script")
```

