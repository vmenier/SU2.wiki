

## Goals

Upon completion of this tutorial, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry, using the SU2 suite and AMG, the adaptive remesher developed at Inria (France). The whole adaptive process is driven by a python script and does not require any knowledge about mesh adaptation from the user.

Mesh adaptation is a non-linear problem that is solved using an itera- tive process presented in Figure 1, where H, S and M denote respectively meshes, solutions and metrics.

![Mesh adaptation algorithm](http://web.stanford.edu/~menier/su2_wiki/mesh_adaptation_su2_amg.png)

Figure (1): Mesh adaptation algorithm.

The following tools will be employed:

* SU2_CFD : performs the direct and adjoint flow simulations.
* AMG : performs the error estimations of the solution, the anisotropic remeshing steps, and the solution interpolations.

## Resources

To run this tutorial, one needs to download a custom version of SU2, which includes the python script that is used to run the adaptive algorithm tt mesh_adaptation_amg.py, as well as updated IOs functions to interface with AMG.~\\

This custom version of SU2 can be downloaded from github using the following commands:

```
  $ git clone https://github.com/vmenier/SU2.git
  $ git checkout meshadaptation
```

Then, instructions on how to build the code from source are provided on the [[Download]] and [[Installation]] pages.

Also, one needs to have a compiled version of AMG installed, and the {\tt PATH} variable set adequately:

```
  $ export PATH=$PATH:/path/to/AMG/executable
```

## Problem setup

This example uses the geometry and the flow conditions of the 3D Onera M6 wing test case: https://github.com/su2code/SU2/wiki/Inviscid-ONERA-M6. 


- Freestream Pressure = 101325.0 N/m2
- Freestream Temperature = 288.15 K
- Freestream Mach number = 0.8395
- Angle of attack (AoA) = 3.06 deg


The goal of this mesh adaptation is to accurately capture the typical "lambda" shock along the upper surface of the lifting wing, by creating anisotropic mesh elements along the shock's directions of anisotropy.
