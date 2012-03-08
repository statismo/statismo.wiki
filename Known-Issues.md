## Compilation 
### Compiling with VTK >= 5.8
**Problem:** Statismo uses HDF5 to store the model. With VTK version 5.8 and greater, VTK also supports HDF5. 
Unfortunately, vtk mangles (redefines) the HDF5 symbols. If the file vtk_libhdf5_mangle.h gets included before 
the original definitions from HDF5, it will result in a link error, as it cannot find the original symbols.   
**Solution:** Make sure that all the headers from statismo are included before you include any VTK headers. 
Another solution is to link against libvtkhdf5 instead of the original libhdf5

### Compiling the ITK Examples with ITK 4.x
**Problem:** The internal structure of the ITK Transform has changed in ITK 4.x. The Fitting example therefore won't compile.<br>
**Solution:** As we have not found time to rewrite transform to for ITK 4.0, the only solution is to work 
with ITK 3.x for model fitting. Contributions are very welcome.
