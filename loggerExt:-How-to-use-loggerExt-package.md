### loggerExt.tcl and pkgIndex.tcl in current working directory
1. make sure two files [loggerExt.tcl](https://github.com/tmduong2000/tcl_loggerExt/blob/master/loggerExt.tcl) and [pkgIndex.tcl](https://github.com/tmduong2000/tcl_loggerExt/blob/master/pkgIndex.tcl) in your current working Tcl script.  If those files don't exist, then download those files and then copy to your working directory.
2. place snippet code before using configureLogger api in your Tcl script

####Code snippet: using loggerExt
```tcl
package require Tcl
package require logger

lappend ::auto_path .
package require loggerExt
namespace import ::loggerExt::*

# -----------------
# your script here
```
.


***
### loggerExt.tcl and pkgIndex.tcl in `other directory`

supposing **`other directory`** is **_/Users/guest/tcl/lib/_**

1. make sure two files [loggerExt.tcl](https://github.com/tmduong2000/tcl_loggerExt/blob/master/loggerExt.tcl) and [pkgIndex.tcl](https://github.com/tmduong2000/tcl_loggerExt/blob/master/pkgIndex.tcl) in this directory **_/Users/guest/tcl/lib/_**.  If those files don't exist, then download those files and then copy to **_/Users/guest/tcl/lib/_**.
2. open file pkgIndex.tcl and change to the following snippet
3. place snippet code before using configureLogger api in your Tcl script

####Code snippet: customize auto_path in pkgIndex.tcl
```tcl
lappend ::auto_path "/Users/guest/tcl/lib/"
package ifneeded loggerExt 1.0.0 [list source [file join "/Users/guest/tcl/lib/" loggerExt.tcl]]
```

<br>
####Code snippet: using loggerExt
```tcl
package require Tcl
package require logger

lappend ::auto_path "/Users/guest/tcl/lib/"
package require loggerExt
namespace import ::loggerExt::*

# -----------------
# your script here
```
.
