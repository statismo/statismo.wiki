## Release 0.81 (Planned release date, 1. October, 2013) 

### Major changes
* Model builder for general Gaussian processes 
    * Unifies the concepts of non-rigid registration and model fitting
    * Allows models to leave the model space
* File format
     * Improved history mechanism to keep track of metadata and parameters used in model building
* New model builders
     * Reduced variance model builder
* Fitting
     * Statistical deformation model transform that uses interpolation. 
       This makes it possible to fit deformation models, which have a different (typically lower) resolution 
       from the reference imaged used in the registration.        
* Various bugfixes and minor improvements


## Release 0.9 (Planned release data, 1st. December 2013)
### Major changes
* Representers
    * Split representer in representation and pre-processing part
    * Standardized Representer format for Mesh and Image representers
* Visualization
    * Add visualization tool that allows to visualize model created with the standard mesh and image representers. 
* Elastix integration
