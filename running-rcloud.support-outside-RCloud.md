To load the rcloud.support from the command line,

Run 
```
ROOT=`pwd` R 
```
to point R to the RCloud directory

In R, run 
```
require(rcloud.support)
rcloud.support:::configure.rcloud("script")
```
