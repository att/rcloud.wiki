**Installing RPython2(R package to embed Python) package**
   * On your console, type the following command
     install.packages("rpython",,"http://rforge.net/",type="source")

After installation if you want to run rpython commands in RCloud ,create an R cell and import the rpython library using " library(rPython)". Following this, you can run the rpython codes in a R cell . The examples for the same can be found in http://cran.r-project.org/web/packages/rPython/rPython.pdf

**Installing IPython(for Ubuntu 13.04)**
   * sudo apt-get install python-software-properties python-dev python-zmq python-matplotlib
   * sudo add-apt-repository ppa:jtaylor/ipython
   * sudo apt-get update 
   * sudo apt-get install ipython

After this, just type "ipython" in you console . If the version of IPython installed is not >= 2.0, then type the command:  sudo pip install --upgrade ipython . That should upgrade IPython to the latest version.

Now, in RCloud, create a Python cell and type some python program. It should be executed successfully
      
    