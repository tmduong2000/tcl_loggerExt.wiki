### Note
* If you haven't read loggerExt usage.  Check out this [link](https://github.com/tmduong2000/tcl_loggerExt/blob/master/USAGE.md) to understand loggerExt api and configureLogger options and its flags<br>
* Also read [tutorial: basic steps to log your message to cvs file](https://github.com/tmduong2000/tcl_loggerExt/wiki/Tutorial:-basic-steps-to-log-your-message-to-cvs-file)

***

### Procedure
* **step 1**: create log service
* **step 2**: configure configOptions by using api setConfigOption
* **step 3**: configure logger which meet your log message format requirements
* **step 4**: try to verify its message in cvs before using in your development

<br>
In this example, I will use "demo_prepend_log_message_to_csv.csv" as sample file.  The log message format will be **[date] [log priority] 'message'** where date must configure with this format **mm/dd/yyyy HH:MM:SS timezone**.
<br>

#### Step 1: creating log service
```tcl
package require Tcl
package require logger

lappend ::auto_path .
package require loggerExt
namespace import ::loggerExt::*
set log2CSV [::logger::init logToCSV]
```

#### Step 2: configuring configOptions
```tcl
setConfigOption filename "demo_prepend_log_message_to_csv.csv"

# default writeaccessmode = "append"
setConfigOption writeaccessmode "prepend"
```

#### Step 3: configuring log message
```tcl
configureLogger ${log2CSV} \
    -levels all\
    -date {%m/%d/%Y %T %Z}\
    -writetype {filename}\
    -filetype {csv}\
    -format {[%date%] _csv_ [%priority%] _csv_ '%message%'}

${log2CSV}::info "Hi Tom,"
after 2000
${log2CSV}::info "Hi Tony, good to see you."
after 3000
${log2CSV}::info "me too."
```

#### Step 4: examining your csv file "demo_prepend_log_message_to_csv.csv"
```tcl
"[02/26/2015 21:59:28 PST]","[info     ]","'me too.'"
"[02/26/2015 21:59:25 PST]","[info     ]","'Hi Tony, good to see you.'"
"[02/26/2015 21:59:23 PST]","[info     ]","'Hi Tom,'"
```

**Note**: the latest log message is being inserted at first line of file.


<br>

Hope this tutorial will helps.

Thanks you for viewing.


***

#####Tuyen Mathew Duong<br>
**Send mail to**: <mailto:tmduong2000@yahoo.com><br>
**My blog**: <http://www.tduongsj.com>