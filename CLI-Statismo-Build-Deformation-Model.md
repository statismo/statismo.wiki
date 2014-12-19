# NAME

statismo-build-deformation-model - builds deformation models from a list of deformation fields

# SYNOPSIS

statismo-buid-deformation-model [*options*] *output-file*

# DESCRIPTION

statismo-build-deformation-model is used to build a deformation model from a given list of deformation fields. 
* All the deformation fields need to have the same domain (i.e. origin, spacing and size) needs to be the same*

# OPTIONS
--noise=*NOISE*
 : Specify the noise variance of the PPCA model. Defaults to 0

--auto-noise 
 : Estimate noise directly from dropped components.

# Examples 
Build a deformation model from the deformation fields specified in the file data.txt

    statismo-build-deformation-model data.txt shapemodel.h5

# SEE ALSO

