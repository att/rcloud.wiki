## Creating RCloud session from a notebook

This wiki discussed API for a webpage to create an RCloud session and call a notebook

## mini.html

The current proof of concept is `mini.html` which wokrs as follows:

  * load minimal RCloud JS dependencies
  * define `onLoad` function that does the following:
    * create an RCloud connection
    * parse `notebook` and `version` query string parameters
    * call the notebook with the ID specified in `notebook` and version `version`
    * assign the result in `window.notebook_result` (so it is accessible by arbitrary callback code later - better ideas are welcome)
    * if the result is a list containing a named element `body`, append its content in the `<body>` DOM element
    * if the result is a list containing a named element `run` which is a function, call it with named list containing the parsed query

There is currently no error handling.

