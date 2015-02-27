##### Pros: <br>
* can append log message to file
* can prepend log message to file
* can insert log message at n-th position of file

##### Cons: <br>
* I/O writing time might be higher when log file size is growing larger
* Log might fail if memory resource isn't enough for writing process
* idea for medium log size 

##### Advantage:
* in case of prepending log, user can see the last log appearing on the first line.
* Openning 100MB log file size with some text editors will need time to process.  Prepending will allow user to see his/her result on screen just after application launches.
* user can have this ascending sort order to integrate or to apply with other application without explicitly writing other function to sort it.

 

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
set logByFName [::logger::init logByFileName]
```
### Step 2: using function setConfigOption to set file name
```tcl
...
setConfigOption filename "demo_log_message_byFileName.txt"
...
```

### Step 3: planning your log message format to log to file
in this example, we are going to lay out very simple log message format

1. all log priorities or log levels will be written to file name **"demo_log_message_byFileName.txt"**.
1. log is containing date-time with following format [abbr. weekday <space> abbr. month <space> mm/dd/yyyy <space> HH:MM:SS <space> timezone] .
1. displaying caller where log is being called.
1. displaying log priority.
1. message enclosed by single quote. 

### Step 4: configuring log message with following above requirement
in this case, we don't need **-channel** option, however, we need two additional option (only available from v1.1.0).  They are **-writetype** and **-filetype**.<br>

Check out [configureLogger option](https://github.com/tmduong2000/tcl_loggerExt/blob/master/USAGE.md#user-content-api-configurelogger-options) to understand each individual option and its associated flag

```tcl
configureLogger ${logfile} \
    -levels all\
    -date {%a %b %m/%d/%Y %T %Z}\
    -writetype {filename}\
    -filetype {txt}\
    -format {[%date%] [%caller%] [%priority%] '%message%'}

${logByFName}::info 'Good morning America'
```

### Step 5: checking your log message from file before applying to your code
the log content in **"demo_log_message_byFileName.txt"** file during calling ${logByFName}::info 'Good morning America' will look like this

```tcl
[Thu Feb 02/26/2015 23:51:29 PST] [global] [info     ] 'Good morning America'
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