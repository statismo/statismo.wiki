The easiest way to use Statismo from your own application is by using CMake. 
Statismo provides the file `statismo-config.cmake`, which sets up variables that hold all the
include directores for statismo and hdf5. 
The file can be found in the folder `lib/cmake/statismo-<<VERSION>>` in your installation directory.

A simple `CMakeLists` file to compile the [Shape model example](https://github.com/statismo/statismo/blob/master/Examples/VTK/BuildShapeModelExample.cxx)
looks like this:
```
CMAKE_MINIMUM_REQUIRED(VERSION 2.8.10)
PROJECT(example)

FIND_PACKAGE(STATISMO REQUIRED)

FIND_PACKAGE(VTK REQUIRED)
include (${VTK_USE_FILE})

FILE(GLOB INCLUDE_FILES *.h)
FILE(GLOB SOURCE_FILES  *.txx *.cpp)

include_directories(${STATISMO_INCLUDE_DIRS} ${STATISMO_HDF5_INCLUDE_DIRS} ${VTK_INCLUDE_DIR})
link_directories(${STATISMO_HDF5_LIBRARY_DIR} ${VTK_LIBRARY_DIR})

add_executable (vtkBuildShapeModelExample BuildShapeModelExample.cxx) 
target_link_libraries (vtkBuildShapeModelExample ${STATISMO_HDF5_LIBRARIES} ${VTK_LIBRARIES})
```

If we use statismo with an application that uses ITK, we should use the HDF5 library that is shipped with ITK, in order to avoid version conflicts. Note that the CMakeLists file does not make use of the `STATISMO_HDF5_XXX` variables, but rather adds the include directories for ITK's HDF5 version.

```
CMAKE_MINIMUM_REQUIRED(VERSION 2.8.10)
PROJECT(example)

FIND_PACKAGE(STATISMO REQUIRED)

FIND_PACKAGE(ITK REQUIRED)
include (${ITK_USE_FILE})


FILE(GLOB INCLUDE_FILES *.h)
FILE(GLOB SOURCE_FILES  *.txx *.cpp)

include_directories(${STATISMO_INCLUDE_DIRS} ${ITK_INCLUDE_DIRS}/itkhdf5 ${ITK_INCLUDE_DIRS}/itkhdf5/cpp ${ITK_INCLUDE_DIRS})
link_directories(${ITK_LIBRARY_DIR})

add_executable (itkBuildDeformationModelExample buildDeformationModel.cpp) 
target_link_libraries (itkBuildDeformationModelExample  ${ITK_LIBRARIES})
```