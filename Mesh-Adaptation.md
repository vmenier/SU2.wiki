![Mesh adaptation algorithm](http://web.stanford.edu/~menier/su2_wiki/mesh_adaptation_su2_amg.png)

## Goals

Upon completion of this tutorial, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry, using the SU2 suite and AMG, the adaptive remesher developed at Inria (France). The whole adaptive process is driven by a python script and does not require any knowledge about mesh adaptation from the user.

Mesh adaptation is a non-linear problem that is solved using an itera- tive process presented in Figure 1, where H, S and M denote respectively meshes, solutions and metrics.

The following tools will be employed:

* SU2 CFD : performs the direct and adjoint flow simulations.
* AMG : performs the error estimations of the solution, the anisotropic remeshing steps, and the solution interpolations.

More details on mesh adaptation in general and on AMG are provided in Section 2.