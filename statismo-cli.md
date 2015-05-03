Within the next few month we intend to provide command line tools for statismo. 
These tools should make it possible to run the basic tasks needed in shape modeling directly from the command line. Together with installation packages for linux / mac, this should make statismo much easier to install and use. No programming experience will be required anymore for model building.

The following list contains proposals for command line tools. Each subpage documents the usage of the tools. The tools will, in a first step, only support shape models and deformation models. Intensity modeling might be added at a later stage.

*This list is very preliminary and likely to change as we start with the implementation!*

## Model building
* [statismo-build-shape-model](CLI Statismo Build Shape Model) Builds a standard PCA shape model 
* [statismo-build-deformation-model](CLI Statismo Build Deformation Model) Builds a PCA deformation model
* [statismo-build-gp-model](CLI Statismo Build GP Model) Builds a shape or deformation model defined by a Gaussian process


## Model transformations
* [statismo-posterior](cli-statismo-posterior) Builds posterior models from existing models
* [statismo-conditional](cli-statismo-condition) Builds conditional models from existing models
* [statismo-reduce](cli-statismo-reduce) Reduces the variance of a given statismo model

## Model exploration
* [statismo-sample](cli-statismo-sample) Draws samples from models

## Model fitting
* [statismo-project](cli-statismo-project) Get the pca coefficient and best reconstruction for a dataset 
* [statismo-fitting](cli-statismo-fitting) Fit a model to a surface or image

## Example usecase
* [Building a femur model](cli-femur-model-example) Shows how we can build a PCA model of the femur
