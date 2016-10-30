Building Instructions
---------------------
For the first initial download, you'll need to run, ```make clean``` to ensure that all the *.d files are removed.

Building should be fairly easy. Required programs:
 - gcc

For building the CondorLang .a library
```
make all
```
To build all and compile the main.cc found in test/main.cc
```
make || make mt
```
To build and play around with the language in the shell
```
make shell
```
To build and perform a memory test, requires [valgrind](http://valgrind.org/) to be installed
```
make mem
```
To clean all object files
```
make clean
```
To debug using terminal, requires [gdb](https://www.gnu.org/software/gdb/) to be installed
```
make d
```