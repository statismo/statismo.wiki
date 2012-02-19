## Compilation 
### Compiling with VTK >= 5.8
**Problem:** Statismo uses HDF5 to store the model. With VTK version 5.8 and greater, VTK also supports HDF5. 
Unfortunately, vtk mangles (redefines) the HDF5 symbols. If the file vtk_libhdf5_mangle.h gets included before 
the original definitions from HDF5, it will result in a link error, as it cannot find the original symbols.   
**Solution:** Make sure that all the headers from statismo are included before you include any VTK headers. 
Another solution is to link against libvtkhdf5 instead of the original libhdf5

