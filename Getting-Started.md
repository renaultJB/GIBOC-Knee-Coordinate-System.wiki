### Getting started

This document provide the method to use the associated code to construct anatomical coordinate systems (ACSs) to the knee bones.

---

The first thing to know is that the **functions to construct ACSs are independent**, each algorithm rely only on the information provided by the geometry of the current bone. It is also important to note that the **algorithms are independent of imaging coordinate systems** as demonstrated in the [paper](https://doi.org/10.1016/j.jbiomech.2018.08.028) (See also Supplementary Material-C).

To construct an ACS the required input is a _.STL_ or _.MSH_ file with as isotropic as possible triangles of 0.5mm characteristic length. When segmenting medical images the general output is a _.STL_ file, this file can be remeshed to 0.5mm isotropic mesh with different software. We provide a function to do it with [GMSH](http://gmsh.info/) (see [How to a Generate Nice Mesh from _.STL_](https://github.com/renaultJB/GIBOC-Knee-Coordinate-System/wiki/How-to-generate-nice-mesh-files)) but it can also be performed in [3-Matic](https://www.materialise.com/en/software/3-matic) and certainly be achieved with [MeshLab](http://www.meshlab.net/) or HyperMesh from Altair.

Once, you have your file you can check the example file ([Example.m](https://github.com/renaultJB/GIBOC-Knee-Coordinate-System/blob/master/Example.m)) and modify it to adapt it to your need to see how to use the functions.

For now the all the algorithm variants are run we the function are called, soon we will implement a way to do allow the user to select the method he wish to use.

If you plan on reading _.MSH_ file generated with GMSH we should link your Matlab software with the Python engine, this is quite easy and well documented [here](https://fr.mathworks.com/help/matlab/matlab_external/install-the-matlab-engine-for-python.html) _**[Not necessary anymore]**_
***
