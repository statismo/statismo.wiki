This example shows how the statismo CLI can be used to work with deformation models. 


# Data
As example datasets, we use the hand images that can be found in the [statismo repository](https://github.com/statismo/statismo/tree/master/data)

# Building a deformation model
The statismo CLI gives us two commands to build a deformation model. The first command can be used to learn a deformation model from given deformation fields. 
```
statismo-build-deformation-model  -l datalist.txt  -d 2 -o deformation-model.h5
```
The textfile ```datalist.txt``` contains the filenames of all the deformation fields that are used to estimate the model (one filename per line). 

A second possibility to define  a deformation model is by specifying the deformations using a Gaussian process. This can be done using the command
```
statismo-build-gp-model -t deformation -d 2 -k gaussian -p 50 -s 50 -n 200 -r df-hand-1.vtk -o deformation-model.h5
```

# Sample example shapes from the model
Once we have built a model we should visualize the deformations by sampling some random samples. 
```
statismo-sample -t deformation -d 2 -i deformation-model.h5 -o df-sample.vtk
```
This command writes a deformation field (names df-sample). We can either visualize this sample directly using Paraview, or visualize its effect when it is applied to an image. This can be achieved using the utility ```statismo-warp-image```:
```
statismo-warp-image -d 2 -i hand_images/hand-0.vtk -f df-sample.vtk -o warped-image.vtk
 ```
