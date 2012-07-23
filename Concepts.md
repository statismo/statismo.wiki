This page explains the main concepts and terminology used in Statismo.
### Dataset
A Shape, Image or Deformation field in some user defined format (such as e.g. a vtk mesh or an itk image).

### Sample
A sample is a representation of a dataset as it is obtained by sampling from the model. In contrast to a dataset, it has the same topology and the same number of points as the model. Furthermore, its pose is standardized and given by the model. Thus, many different datasets may have the same representation as a sample.

The exact relationship between a dataset and a sample is defined by the [Representer](Representer). A representer may for example choose to align the datasets to a common reference before building the model. Another, very fancy, representer may even do a non-rigid registration of the datasets.

### Representer
Representer is a class that abstracts all dataset specific aspects from the library. It provides a unified interface for creating, reading or writing datasets, etc. (i.e. it is an adapter). Furthermore, it defines the methods to convert a dataset into the sample representation used by the model. See [Representer](Representer) for details.
