## # **Push Button Routine Builder** #
---------------

### **Description** ###
* This tool excepts a path to an input `*.csv` file of push button metadata and builds an RSLogix importable `*.L5X` file.

### **Syntax** ###
```
> BuildPBRoutine <Path/To/Input/File.csv> <[OPTIONAL] Path/To/Output/File.L5X>
```
### **Usage Example** ###
```
.../
   fooPath/
      PB.csv
      barFile
```
```
C:\...\fooPath> BuildPBRoutine PB.csv PB.L5X
```
### **CSV File Formatting** ###

Tag Name | Type (1 = *One Button*, 2 = *Two Button*) | Scope (0 = *Controller*, 1 = *Program*) | Description 
--- | --- | --- | ---
SomeButton | 1 | 0 | Does Some Stuff
AnotherButton | 2 | 1 | Does Other Stuff
... | ... | ... | ...
LastButton | 1 | 1 | Does All the Stuff