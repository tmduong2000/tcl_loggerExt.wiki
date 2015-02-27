##### Pros: <br>
low I/O writing latency<br>
idea for large log file size
##### Cons: <br>
only append log message to end of file

<br>
**Future version**: will support **-verbosity** option to display log message to screen when writing log to file or to Database

***
### Step 1: creating log service 
in this example, loggerExt.tcl and pkgIndex.tcl in current working directory
```tcl
package require Tcl
package require logger

lappend ::auto_path .
package require loggerExt
namespace import ::loggerExt::*
...
...
set log2File [::logger::init logToFile]
```
### Step 2: instantiating file stream
* open file with file access mode "append"
* configure file handler with zero buffering size

Check out this blog [Tcl logger – part 1: understanding and using close, flush, fconfigure -buffering](http://www.tduongsj.com/2014/12/04/tcl-logger-part-1-understanding-and-using-close-flush-fconfigure-buffering)

```tcl
...
set fileName {demo_log.txt}
set fH [open $fileName a]
fconfigure $fH -buffering none
...
```

### Step 3: planning your log message format to log to file
in this example, we are going to lay out very simple log message format

1. all log priorities or log levels will be written to file handler.
1. log is containing date-time with following format [abbr. weekday <space> abbr. month <space> mm/dd/yyyy <space> HH:MM:SS <space> timezone] .
1. displaying caller where log is being called.
1. displaying log priority.
1. message enclosed by single quote. 

### Step 4: configuring log message with following above requirement

```tcl
configureLogger ${logfile} \
    -channel $fH\
    -levels all\
    -date {%a %b %m/%d/%Y %T %Z}\
    -format {[%date%] [%caller%] [%priority%] '%message%'}

${log2File}::info 'Good morning America'
```

### Step 5: checking your log message from file before applying to your code
the log content in demo_log.txt file during calling ${log2File}::info 'Good morning America' will look like this

```tcl
[Thu Feb 02/26/2015 23:03:53 PST] [global] [info     ] 'Good morning America'
```

##### Verifying message before using it:

* log message(s) must be written in demo_log.txt file.
* the date **[Thu Feb 02/26/2015 23:03:53 PST]** format meet a requirement.
* we call this log at global scope so that we expect **[global]** data in log.
* we expect to see message being logged with this **[info     ]** priority.
* we expect message being enclosed with single quote.

<br>

Hope this tutorial will helps.

Thanks you for viewing.


***

#####Tuyen Mathew Duong<br>
**Send mail to**: <mailto:tmduong2000@yahoo.com><br>
**My blog**: <http://www.tduongsj.com>
 