CyTI was on hold for a while, though I started work on it again in December 2014. The following things are currently possible:

* Connecting to a calculator
 - `calc = cyti.connect()`, which is basically equivalent to:
 - `calc = cyti.find_connections()[0].connect()`
* Retrieving a list of files
 - `calc.get_file_list()`
* Retrieving a variable and, for some types, converting it to an appropriate Python type
 - `calc["real", "A"]`
 - `calc["list", 1]`
 - `calc.get("program", "MYPROG")`
* Sending variables and, for some types, converting Python types to TI types
 - `calc["real", "A"] = 42`
 - `calc.send("list", 1, [1, 2, 3])`
 - `calc[:] = variable_loaded_from_file`
* Deleting variables
 - `del calc["list", "TEST"]`
 - `calc.delete("real", "A")`

The following are some goals for the project (in no particular order):

* Being able to save/load variables to/from files
* Improved handling of certain types
 - Primarily complex types, matrices, and "settings" variables like GDBs and Window
 - Strings (and programs/y-variables by extension) and pictures could possibly be enhanced
 - Functionality for groups and apps would basically be saving to and loading from files
* Support for more calculators
 - So far, development and testing have been done exclusively with the TI-84+ Silver Edition. This does seem to be a popular calculator, but it only scratches the surface of what libti* can handle.
* Testing and documentation, which are essentially nonexistent at the time of writing