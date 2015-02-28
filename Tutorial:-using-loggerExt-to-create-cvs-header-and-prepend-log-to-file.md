### Note
* If you haven't read loggerExt usage.  Check out this [link](https://github.com/tmduong2000/tcl_loggerExt/blob/master/USAGE.md) to understand loggerExt api and configureLogger options and its flags<br>
* Also read [tutorial: basic steps to log your message to cvs file](https://github.com/tmduong2000/tcl_loggerExt/wiki/Tutorial:-basic-steps-to-log-your-message-to-cvs-file)

***

### Procedure
* **step 1**: create log service for csv header
* **step 2**: configure configOptions by using api setConfigOption
* **step 3**: configure logger which will meet csv header
* **step 4**: call one log to write header to file
* **step 5**: create log service for csv body
* **step 6**: configure configOptions
* **step 7**: configure logger which will meet log message requirement
* **step 8**: call some logs to writing to csv file and verify 

<br>
In this example, I will use "demo_header_append_log_message_to_csv.csv" as sample file.  The csv header will be "date", "log level", and "data".  After that, the message format logging to csv file will have the following **[date] [log priority] 'message'** where date must configure with this format **mm/dd/yyyy HH:MM:SS timezone**.
<br>

#### Step 1: creating csv header log service
```tcl
package require Tcl
package require logger

lappend ::auto_path .
package require loggerExt
namespace import ::loggerExt::*
set logHeaderCSV [::logger::init logHeaderCSV]
```

#### Step 2: configuring configOptions for csv header log
```tcl
setConfigOption filename "demo_header_prepend_log_message_to_csv.csv"

# default writeaccessmode = "append"
setConfigOption writeaccessmode "append"

# header always insert at line 1
setConfigOption prependposition "0"
```

#### Step 3: configuring log message for csv header log
```tcl
configureLogger ${logHeaderCSV} \
    -levels all\
    -custom1 {date}\
    -custom2 {log level}\
    -custom3 {data}\
    -writetype {filename}\
    -filetype {csv}\
    -format {%custom1% _csv_ %custom2% _csv_ %custom3}
```

**Note**: using logger to create csv header to ensure that all data in csv format.

#### Step 4: calling one log to write csv header to file
```tcl
${log}::info "dont' care"
```

**Note**: since we only want log csv header to file, we don't really care about message.

#### Step 5: creating csv body log
```tcl
set logBodyCSV [::logger::init logBodyCSV]
```

#### Step 6: configuring configOptions for csv body log
```tcl
# default writeaccessmode = "append"
setConfigOption writeaccessmode "prepend"

# insert log after csv header (in other word, inserting log at line 2-th)
setConfigOption prependposition "1"
```

#### Step 7: configuring log message for csv body
```tcl
configureLogger ${logBodyCSV} \
    -levels all\
    -date {%m/%d/%Y %T %Z}\
    -writetype {filename}\
    -filetype {csv}\
    -format {[%date%] _csv_ [%priority%] _csv_ '%message%'}

${log2CSV}::info 'Hi Tom,'
after 2000
${log2CSV}::info "Hi Tony, good to see you."
after 1000
${log2CSV}::info "me too."
```

#### Step 8: examining your csv file "demo_header_prepend_log_message_to_csv.csv"
```tcl
"date","log level","data"
"[02/26/2015 23:05:44 PST]","[info     ]","'me too.'"
"[02/26/2015 23:05:42 PST]","[info     ]","'Hi Tony, good to see you.'"
"[02/26/2015 23:05:41 PST]","[info     ]","'Hi Tom,'"
```


**Note**: the latest log message is being inserted at just after csv header line.


<br>

Hope this tutorial will helps.

Thanks you for viewing.


***

#####Tuyen Mathew Duong<br>
**Send mail to**: <mailto:tmduong2000@yahoo.com><br>
**My blog**: <http://www.tduongsj.com>