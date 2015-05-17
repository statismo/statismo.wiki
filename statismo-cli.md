This page describes a number of tools, which make it possible to perform shape modelling directly from the command line. 

*The tools are currently only available in the development branch and are still in a testing phase. The interface might change in future releases.*

## Model building
* [statismo-build-shape-model](CLI Statismo Build Shape Model) Builds a standard PCA shape model 
* [statismo-build-deformation-model](CLI Statismo Build Deformation Model) Builds a PCA deformation model
* [statismo-build-gp-model](CLI Statismo Build GP Model) Builds a shape or deformation model defined by a Gaussian process


## Model transformations
* [statismo-posterior](cli-statismo-posterior) Builds posterior models from existing models
* [statismo-reduce-model](cli-statismo-reduce) Reduces the variance of a given statismo model

## Model exploration
* [statismo-sample](cli-statismo-sample) Draws samples from models
* [statismo-warp-image](cli-statismo-warp-image)  Applies a deformation field to an image

## Model fitting
* [statismo-fit-surface](cli-statismo-fit-surface) Fits a model iteratively in to a target mesh
* [statismo-fit-image](cli-statismo-fit-image) Fits a model iteratively to an image

## Example use cases
* [Building a femur model](cli-femur-model-example) Shows how to build a PCA model from example surfaces.
* [Deformation models](cli-deformation-model-example) Shows how to work with deformation models
