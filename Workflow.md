## Open a Log  
![Open Log](https://github.com/habjoc/logwizard/blob/master/src/images/open_log.png)

LogWizard supports a number of types of logs:  
* Log files
  - Files with a single log message per file
  - Part-per-line log files
  - CSV files (comma-separated values files)
  - XML files
  - JSON files
* Windows Event Logs
  - Local and remote
* Debug Viewer
  - Output via OutputDebugString function
* Database
  - Supports databases such as MSSQL, Oracle, SQLite

Each type of log supports different parameters, most notably [syntax](http://github.com/habjoc/logwizard/wiki/Syntax) for log files. These can be set when using "File >> Open Log" to open a log, not when using drag and drop.

## Navigation
At the core of LogWizard is the concept of a View. The View is just what the name suggests - a filtered subset of the existing log that you are looking at.

* A View is a combination of Filters, each yielding some information.
* The Filters are OR-ed, and all the lines that match them are shown in the View.
* The first filter that matches gives the color of the line - it's a very easy way to distinguish the importance of each information.

More about filters [here](https://github.com/habjoc/logwizard/wiki/Filters).

Simply start typing to quickly find information, and navigate these matches using F3 and Shift+F3.

Use "View" to toggle a number of elements.

For more advanced navigation you can use [Hotkeys](https://github.com/habjoc/logwizard/wiki/Hotkeys).