Selenium is the tool of choice for automated testing of browsers.  
Selenium provides an IDE with macro-like features, but this is supported for Firefox.   
Selenium provides APIs to work via code, and Chromium project has a webdriver for Chrome.  
APIs are available in Java,Javascript and Python.  
  
Sample implementation is put up on https://github.com/goingkilo/cloudytests  
Sample code launches browser, logs in into rcloud via github ( prompting user for id/password),
then enters token R code sample in Rcloud. Examples exist for both Java and Python  
(Python APIs for the webdriver are at http://selenium-python.readthedocs.org/en/latest/api.html  )  

Testing the right -hand side menus
collapseOne and collapseTwo elements are rendered dynamically and are not visible through View-source.
Hence, Selenium stops at this point. Individual test cases need to be in Qunit . Investigating currently.
 
Jenkins is a candidate for the CI server