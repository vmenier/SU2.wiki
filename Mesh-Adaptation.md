
![Mesh adaptation algorithm](http://web.stanford.edu/~menier/su2_wiki/adap_amg_su2_collage.png)

## Goals

Upon completion of one of these tutorials, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry, using the SU2 suite and AMG, the adaptive remesher developed at Inria (France). The whole adaptive process is driven by a python script and does not require any knowledge about mesh adaptation from the user.

Mesh adaptation is a non-linear problem that is solved using an iterative process presented in Figure 1, where H, S and M denote respectively meshes, solutions and metrics.

![Mesh adaptation algorithm](http://web.stanford.edu/~menier/su2_wiki/mesh_adaptation_su2_amg.png)

Figure (1): Mesh adaptation algorithm.

The following tools will be employed:

* SU2_CFD : performs the direct and adjoint flow simulations.
* AMG : performs the error estimations of the solution, the anisotropic remeshing steps, and the solution interpolations.

The three test cases we present here are the following:

- [[3D wedge]] : simple geometry, oblique shock capturing,  light meshes (10000 vertices), 
- [[Onera M6 wing]] : capture of a lambda shock, around 136000 vertices in the final mesh, 
- [[Transonic CRM]] : half wing body configuration, capture of shocks on the geometry and of wake vortices, around 3 Million vertices in the final mesh.

## Resources

To run this tutorial, one needs to download a custom version of SU2, which includes the python script that is used to run the adaptive algorithm tt mesh_adaptation_amg.py, as well as updated IOs functions to interface with AMG.

This custom version of SU2 can be downloaded from github using the following commands:

```
  $ git clone https://github.com/vmenier/SU2.git
  $ git checkout meshadaptation
```

Then, instructions on how to build the code from source are provided on the [[Download]] and [[Installation]] pages.

Also, one needs to have a compiled version of AMG installed, and the $PATH variable set adequately:

```
  $ export PATH=$PATH:/path/to/AMG/executable
```


## Visualization

The adapted meshes are written in the Inria mesh format, about which information can be found here : [description of the .meshb format](https://www.rocq.inria.fr/gamma/gamma/Membres/CIPD/Loic.Marechal/Research/libMesh.html).

These meshes and their corresponding solutions can be visualized using Vizir, a free visualization application : [Download vizir](https://www.rocq.inria.fr/gamma/gamma/vizir/).

SU2 meshes will be added as outputs shortly.

## Results







