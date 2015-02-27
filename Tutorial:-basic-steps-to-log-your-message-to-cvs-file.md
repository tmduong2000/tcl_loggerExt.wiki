##### Pros: <br>
* can append or prepend log message to cvs file
* can insert log message at n-th position of cvs file
* can use this log cvs format file to import to database
* can use this log cvs format file to open with other Spreadsheet application

##### Cons: <br>
* I/O writing time might be higher when log file size is growing larger
* Log might fail if memory resource isn't enough for writing process
* idea for medium log size 
* current implementation **ONLY supports** writing log to cvs file through file name.  **Will support writing to file stream in future version**.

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
set log2CSV [::logger::init logToCSV]
```
### Step 2: using function setConfigOption to set some setting such as filename, writeaccessmode, or separator

by default, 
* writeaccessmode is "**append**"
* separator is "**\_csv\_**"

```tcl
...
setConfigOption filename "demo_append_log_message_to_csv.txt"

# default writeaccessmode = "append"
# setConfigOption writeaccessmode "append"

# default separator = "_csv_"
# setConfigOption separator "_csv_"
...
```

### Step 3: planning your log message format to log to file
in this example, we are going to lay out very simple log message format

1. all log priorities or log levels will be written to file name **"demo_append_log_message_to_csv.txt"**.
1. log is containing date-time with following format [abbr. weekday <space> abbr. month <space> mm/dd/yyyy <space> HH:MM:SS <space> timezone] .
1. displaying caller where log is being called.
1. displaying log priority.
1. message enclosed by single quote. 

### Step 4: configuring log message with following above requirement
in this case, we don't need **-channel** option, however, we need two additional option (only available from v1.1.0).  They are **-writetype** and **-filetype**.<br>

Check out [configureLogger option](https://github.com/tmduong2000/tcl_loggerExt/blob/master/USAGE.md#user-content-api-configurelogger-options) to understand each individual option and its associated flag

```tcl
configureLogger ${log2CSV} \
    -levels all\
    -date {%a %b %m/%d/%Y %T %Z}\
    -writetype {filename}\
    -filetype {csv}\
    -format {[%date%] _csv_ [%caller%] _csv_ [%priority%] _csv_ '%message%'}

${log2CSV}::info 'Good morning America'
```

### Step 5: checking your log message from file before applying to your code
the log content in **"demo_append_log_message_to_csv.txt"** file during calling ${log2CSV}::info 'Good morning America' will look like this

```tcl
"[Thu Feb 02/26/2015 23:51:29 PST]","[global]","[info     ]","'Good morning America'"
```

##### Verifying message before using it:

* log message(s) must be written in demo_append_log_message_to_csv.txt file.
* the date **"[Thu Feb 02/26/2015 23:03:53 PST]"** format meet a requirement.
* we call this log at global scope so that we expect **"[global]"** data in log.
* we expect to see message being logged with this **"[info     ]"** priority.
* we expect message being enclosed with inner single quote and outer double quote.
* each flag will separate by comma.

<br>

Hope this tutorial will helps.

Thanks you for viewing.


***

#####Tuyen Mathew Duong<br>
**Send mail to**: <mailto:tmduong2000@yahoo.com><br>
**My blog**: <http://www.tduongsj.com>