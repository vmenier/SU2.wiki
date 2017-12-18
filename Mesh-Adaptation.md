
![Logo AMG Adaptive Mesh Generation](http://pages.saclay.inria.fr/adrien.loseille/imgs/main/AMG-logo.jpg) ![Logo AMG Adaptive Mesh Generation](http://pages.saclay.inria.fr/adrien.loseille/imgs/main/SU2-logo.jpg)
## Goals

Upon completion of one of these tutorials, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry, using the [SU2 suite](https://su2code.github.io) and [AMG Library](http://pages.saclay.inria.fr/adrien.loseille/index.php?page=softwares), the adaptive remesher developed at Inria (France). The whole adaptive process is driven by a python script and does not require any knowledge about mesh adaptation from the user.

Mesh adaptation is a non-linear problem that is solved using an iterative process presented in Figure 1, where H, S and M denote respectively meshes, solutions and metrics.

![Mesh adaptation algorithm](http://web.stanford.edu/~menier/su2_wiki/mesh_adaptation_su2_amg.png)

Figure (1): Mesh adaptation algorithm.

The following tools will be employed:

* SU2_CFD : performs the direct and adjoint flow simulations.
* AMG : performs the error estimations of the solution, the anisotropic remeshing steps, and the solution interpolations.

## Viscous mesh adaptation 

When running a Reynolds-Averaged Navier-Stokes (RANS) simulation, an accurate prediction of viscous phenomena in near-wall regions (boundary layers) is crucial for the accuracy of the whole solution. These boundary layers require quasi-structured meshes, for which only little work exists in an adaptative context. 

RANS mesh adaptation  capabilities are available using SU2 and AMG, which consist in freezing the boundary layer mesh and adapting the rest of the domain. An adaptation of the boundary layer region will be made available in the near future.

## Installation and test cases 

Instructions on how to install the necessary custom version of SU2 can be found here: [[Mesh Adaptation Installation]]. 

### Inviscid mesh adaptation 

- [[3D wedge]] : simple geometry, oblique shock capturing,  light meshes (10000 vertices), 
- [[Onera M6 wing]] : capture of a lambda shock, around 136000 vertices in the final mesh, 
- [[Transonic CRM]] : half wing body configuration, capture of shocks on the geometry and of wake vortices, around 3 Million vertices in the final mesh.

### Viscous mesh adaptation

- [[Viscous Mesh Adaptation]] : Generic space flyer geometry at Mach 2.