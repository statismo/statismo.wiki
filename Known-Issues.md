### Debug compilation on Windows gives linking errors
*Problem*: On some windows systems you may encounter linking problems when compiling your application in debug mode. The reason is, that currently Statismo build the hdf5 library in release mode during installation. 

*Solution*: Compile your application in Release mode
* Explicitly link against a hdf5 library that was compiled in debug mode

*We currently don't know how to properly fix this issue, as we are neither Windows nor CMake gurus. 
Any help is greatly appreciated.*
