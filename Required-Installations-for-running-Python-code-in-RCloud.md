## RCloud Python support

There are two levels of support - embedding Python in the R session and using Python cells in notebook. The latter requires the former.

### Installing rpython2

**Installing rpython2 (R package to embed Python) package**

  Make sure you have Python development files. On Ubuntu that is achieved by

    sudo apt-get install python-dev

  On OSX that's
    brew install python

  Then in R console, type the following

     install.packages("rpython2",,"http://rforge.net/",type="source")

After installation if you want to run rpython2 commands in RCloud, create an R cell and attach the rpython package using `library(rpython2)`. Following this, you can run the rpython code in an R cell. 

If you want full Python cell support available in the development version of RCloud, you will also need IPython installed as follows:

### Installing IPython

**Installing IPython (for Ubuntu 14.04)**

    sudo apt-get install python-dev python-zmq python-matplotlib ipython

**Installing IPython (for Ubuntu 12.04-13.10)**

Older Ubuntu versions come with IPython that is too old to use, so you have to use a PPA to install a  more recent version:

    sudo apt-get install python-software-properties python-dev python-zmq python-matplotlib
    sudo add-apt-repository ppa:jtaylor/ipython
    sudo apt-get update 
    sudo apt-get install ipython

(Note: for Ubuntu 14.04 you can use the same PPA as well to get IPython 2.x which is not required but more recent).

**Installing via pip**

If you want to use latest manually compiled IPython, use `pip` *instead* of the above Ubuntu instructions:

    pip install ipython

Re-start RCloud create a Python cell and type some Python program. It should be executed successfully.

We can't really cover all the possible dependencies.  Some other dependencies that helped on OSX include:

    brew install pkg-config
    brew install freetype
    pip install pyzmq
    pip install matplotlib