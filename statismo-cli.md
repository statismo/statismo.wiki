This page describes a number of tools, which make it possible to perform shape modelling directly from the command line. 

*The tools are currently only available in the development branch and are still in a testing phase. The interface might change in future releases.*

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
