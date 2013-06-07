### Debug compilation on Windows gives linking errors
*Problem*: On some windows systems you may encounter linking problems when compiling your application in debug mode. The reason is, that currently Statismo build the hdf5 library in release mode during installation. 
*Possible Solutions*: 

- Compile your application in Release mode
- Change the HDF5_BUILD_TYPE to DEBUG in CMake and recompile
- Use an external HDF5 Library (Set USE_EXTERNAL_HDF5 in CMake)

In case you compile against VTK or ITK, make sure that these toolkits are also compiled in debug mode. 

*We currently don't know how to properly fix this issue, as we are neither Windows nor CMake gurus. 
Any help is greatly appreciated.*

### Compilation on Windows fails due to missing HDF5 folder
*Problem*: On some versions of Windows it may happen that the HDF5 folder in the build directory is not created during compilation. 

*Solution*: 
Create the folder manually and rerun compilation.

### Python Wrapping on Windows
* Problem*: On some versions of Windows, the Python Wrapping seems to cause link errors. 
Unfortunately we currently don't have a solution for it, nor the capacity to look at this issue in depth. 
Hints or contributions are greatly appreciated.
