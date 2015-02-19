% STATISMO-SAMPLE(8)

# NAME

statismo-sample - draws samples from a model

# SYNOPSIS

statismo-sample [*options*] -i *input-file* *output-file*

# DESCRIPTION

statismo-sample is used to draw samples from a model. It's possible to draw different samples such as the mean, a random sample or a sample with given parameters.

# OPTIONS

-m, \--mean 
:	Draws the mean from the model and saves it.

-p, \--parameters *PARAMETERS*
:	*PARAMETERS* is a list of parameters and their position that will be used to draw a sample. Parameters are speciefied in the following format: **POSITION1**:**VALUE1** **POSITIONn**:**VALUEn**. Unspecified parameters will be set to 0.

format: 1:2 (position:value)

-t \--type *TYPE*
:	Specifies the type of the model. *TYPE* can either be **shape** or **deformation**.

-i \--input-file *MODEL_FILE*
:	*MODEL_FILE* is the path to the model.

-o, \--output-file *OUTPUT_FILE*
:	*OUTPUT_FILE* is the path where the newly build model will be saved.




 
# Examples 
Draw a random sample:

    statismo-sample -i model.h5 sample.vtk
    
Draw the mean:

    statismo-sample -m -i model.h5 mean.vtk
    
Draw a sample with the 1st parameter set to 1, the 5th parameter set to 0.1 and the 10th parameter set to 2.5:

    statismo-sample -p 0:1 4:0.1 9:2.5 -i model.h5 sample.vtk

    

# SEE ALSO

 
