### Step 1: making sure loggerExt library is ready
For full detail, check out [loggerExt: How to use loggerExt package document](https://github.com/tmduong2000/tcl_loggerExt/wiki/loggerExt:-How-to-use-loggerExt-package)
### Step 2: creating log service
in this example, loggerExt.tcl and pkgIndex.tcl in current working directory

```tcl
package require Tcl
package require logger

lappend ::auto_path .
package require loggerExt
namespace import ::loggerExt::*
...
...
set log [::logger::init logConsole]

```

### Step 3: planning your log message format
Laying out log message format is probably an agreement between developers and users or decision from developers.

1. most log message is containing date and time.
1. log priority (i.e. log level) is also important too.
1. where a log message will go such as to screen or saving to file.
1. Depending on log usage, we can add additional data in log message.  For example, when developers look at log message, they would like to know where log is being invoked.
1. in advance usage, user will ask a question that is these logs useful? can it re-use with other tool?
1. just gather requirement from user or customer to layout your log message format 


### Step 4: configuring log message with ::loggerExt::configureLogger
one example of configuring your log message with ::loggerExt::configureLogger.  Check out this [usage](https://github.com/tmduong2000/tcl_loggerExt/blob/master/USAGE.md) link for full detail.

```tcl
# configure all log levels with
#   - france-date-style at the following format
#        abbr. weekday and time zone (e.g Dec 11-12-2014 PST),
#   - user name
#   - caller where log is invoked
#   - log service name
#   - log prirority
#   - message is enclosed by double quoute, other are enclosed by square bracket

set log [::logger::init logConsole]
configureLogger ${log} \
    -levels {all}\
    -custom {[exec date "+%a %d-%m-%Y %T %Z"]}\
    -format {[%custom%] [%caller%]\
        [%category%] [%priority%] "%message%"}

${log}::info "Good morning America"
```

### Step 5: checking your log message before applying to your code
the output of calling ${log}::info "Good morning America" will look like this

```tcl
[Thu 26-02-2015 21:59:24 PST] [global] [logConsole] [info     ] "Good morning America"
```

#### Verifying message before using it:
* this date **[Thu 26-02-2015 21:59:24 PST]** displays as the above requirement which is France-date style with abbr. of weekday and time zone.
* we see **[global]** because we call this log at global scope.
* **[logConsole]** is log service name.
* **[info     ]** is log priority or log level.  In this case, info priority is being used.
* **"Good morning America"** is a user provided message.

<br>

Hope this tutorial will helps.

Thanks you for viewing.


***

#####Tuyen Mathew Duong<br>
**Send mail to**: <mailto:tmduong2000@yahoo.com><br>
**My blog**: <http://www.tduongsj.com>

