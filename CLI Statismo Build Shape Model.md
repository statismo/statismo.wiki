# NAME

statismo-build-shape-model - builds shape or deformation models

# SYNOPSIS

statismo-buid-model [*options*] *output-file*

# DESCRIPTION

statismo-build-model is used to build a model from a given list of datsets
or a specified kernel. 
In the simplest case, a model can be built from existing meshes with the following command

    statismo-build-model --type=shape --data-list data.txt reference shapemodel.h5

In this case the file data.txt contains a list of filenames of meshes (which are already in correspondence) and writes a model called shapemodel.h5

# OPTIONS
-t *TYPE*, \--type=*TYPE* 
 :  Specify the type of the model. *TYPE* can be 
    `shape` (for shape models) or `deformation` (for deformation models).
-r *FILE*, \--reference=*FILE* 
 : Specify the reference used for model building.
-p *PROCRUSTES-MODE*, \--procrustes=*PROCRUSTES_MODE*
 : Specify how the data is aligned. *PROCRUSTES_MODE* can be `reference` (aligns all datasets rigidly to the reference) `GPA` alignes all the datasets to the population mean. This option is only available when *TYPE* is `shape`.

# Examples 

# SEE ALSO

