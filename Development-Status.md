As of the latest update to this page, the following things are possible:

* Connecting to a calculator and getting info
 - `calc = cyti.connect()`, which is basically equivalent to:
 - `calc = cyti.find_connections()[0].connect()`
 - `calc.is_ready()` to get the status
 - `calc.get_id()` to get the calculator's unique ID
* Retrieving a list of files
 - `calc.get_file_list()` for a list of everything you can retrieve
* Retrieving a variable and, for some types, converting it to an appropriate Python type
 - `calc.get("number", "A")` to get the value of A (real or complex) as a Python int or complex
 - `calc.get("list", 1)` to get L1 (real or complex) as a Python list
 - `calc.get("program", "MYPROG")` to get an object with the program data (no conversion)
 - `calc.get("real_list", "LIST", raw = True)` to get an object and explicitly disable conversion
* Sending variables and, for some types, converting Python types to TI types
 - `calc.send("number", "A", 42)` to set A to 42 on the calculator
 - `calc.send("number", "B", 5+3j)` to give a variable a complex value
 - `calc.send("list", 1, [1, 2, 3])` to set L1 to the given list
 - `calc.send(raw_variable)` to send a variable that hasn't been converted
* Deleting variables
 - `calc.delete("real", "A")` to delete (careful, there's no confirmation!)

The following are some goals for the project (in no particular order):

* Being able to save/load variables to/from files
* Improved handling of certain types
 - Primarily complex types, matrices, and "settings" variables like GDBs and Window
 - Strings (and programs/y-variables by extension) and pictures could possibly be enhanced
 - Functionality for groups and apps would basically be saving to and loading from files
* Support for more calculators
 - So far, development and testing have been done exclusively with the TI-84+ Silver Edition. This only scratches the surface of what libti* can handle, and the new color editions are largely replacing this model.
* Testing and documentation, which are essentially nonexistent at the time of writing