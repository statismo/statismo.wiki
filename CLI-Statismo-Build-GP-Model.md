# NAME

statismo-build-gp-model - builds shape or deformation models from a given gaussian process definition

# SYNOPSIS

statismo-buid-gp-model [*options*] *reference-file* *output-file*

# DESCRIPTION

statismo-build-gp-model is used to build a shape or deformation model from a gaussian process definition.

# OPTIONS
-t *TYPE*, \--type=*TYPE*
 : Specify the type of the model. *TYPE* can either be `shape` or `deformation`.

-k *KERNEL*, \--kernel=*KERNEL* 
 : Specify the kernel (covariance function) of the gaussian process.
   Supported kernels are currently `Gauss` `EBS` `Matern`

-p *KERNEL-PARAMETERS*, \--parameters=*KERNEL-PARAMETERS
  : Specify the kernel parameters. The exact parameter depend on the kernel

-s *SCALE*, \--scale=*SCALE* 
  : A scaling factor that determines the size of the average deformation.

# Examples 

# SEE ALSO

