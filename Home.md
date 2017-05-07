# Introduction
Statismo provides a flexible framework for generating and manipulating Statistical Shape and Image Models.

The idea behind such models is to generate a compact, low dimensional probability distribution model of the variability, such that new, statistical plausible samples may be extracted, or that a given object may be approximated through a small set of parameters. The most commonly known examples of such models are the Eigenfaces model ([Eigenfaces](http://www.mitpressjournals.org/doi/abs/10.1162/jocn.1991.3.1.71)), Active Shape and Appearence models ([ASM](http://www.isbe.man.ac.uk/~bim/Papers/cootes_cviu95.pdf), [AAM](http://www.springerlink.com/index/c712248712m22333.pdf)) and the 3D Morphable Model ([3DMM](http://dl.acm.org/citation.cfm?id=311556)).
Statismo can be used to build and represent all of these models. 

Statismo is designed to be independent of the representation of the given data set and can thus be used with many different standard libraries such as [VTK](http://www.vtk.org) and [ITK](http://www.itk.org). The link to these libraries is given by a special Representer class, which abstracts all library specific representations and also provides methods to convert the datasets to the vector representation used by Statismo.

### More information
* [Building statismo](wiki/buildinstructions)
* [Statismo Command Line Interface](wiki/statismo-cli)
* [Quickstart guide](wiki/Quickstart-Guide)
* [Statismo Documentation](wiki/Documentation)
* [Compiling an application that uses statismo](wiki/compilation)
* [Statismo Viewer](wiki/Statismo-Viewer)
* [Roadmap](wiki/roadmap)
* [How to contribute](wiki/How-to-contribute)
* [Known Issues](wiki/Known-Issues)

