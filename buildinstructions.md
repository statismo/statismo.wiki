#Building statismo

In the minimal configuration, statismo depends on [Eigen](http://eigen.tuxfamily.org), [Boost](http://www.boost.org) and [HDF5](http://www.hdfgroup.org). For building the example programs, also [ITK](http://www.itk.org) and [VTK](http://www.vtk.org)  need to be installed. To make the installation easier, statismo provides a superbuild that downloads and compiles all the dependencies.

Statismo uses [CMake](http://www.cmake.org) as a build system and the build follows a typical cmake workflow. 

#### Building the superbuild 

We illustrate the workflow for unix systems, assuming that the statismo sources are in the folder statismo-src-dir. 

```
mkdir build   # create a build directory
cd build
ccmake statismo-src-dir/superbuild
```

In the dialog, the dependencies that should be built by the system are selected, or the corresponding path of the system libraries are set. To build all dependencies, type

```
make 
```


#### Configuring and installing statismo

After all dependencies have been set up, statismo itself can be configured and install
```
cd Statismo-build
ccmake .
```

Here, statismo specific options can be configured. Once this is done, type
```
make install
```
to install statismo in the installation directory that was specified in the previous step.

#### Buidling an application that uses statismo as a library

The easiest way to use Statismo from your own application is by using CMake. 
Statismo provides the file `statismo-config.cmake`, which sets up the necessary variables and directory path for using statismo from an external project. 
The file can be found in the folder `lib/cmake/statismo-<<VERSION>>` in your installation directory.

An example ```CMakeLists.txt``` files that illustrates how to build a project that uses statismo together with ITK or VTK can be found [here](https://github.com/statismo/statismo-build-examples).

