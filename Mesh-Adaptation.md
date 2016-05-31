

## Goals

Upon completion of this tutorial, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry, using the SU2 suite and AMG, the adaptive remesher developed at Inria (France). The whole adaptive process is driven by a python script and does not require any knowledge about mesh adaptation from the user.

Mesh adaptation is a non-linear problem that is solved using an iterative process presented in Figure 1, where H, S and M denote respectively meshes, solutions and metrics.

![Mesh adaptation algorithm](http://web.stanford.edu/~menier/su2_wiki/mesh_adaptation_su2_amg.png)

Figure (1): Mesh adaptation algorithm.

The following tools will be employed:

* SU2_CFD : performs the direct and adjoint flow simulations.
* AMG : performs the error estimations of the solution, the anisotropic remeshing steps, and the solution interpolations.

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

## Problem setup

This example uses the geometry and the flow conditions of the 3D Onera M6 wing test case: https://github.com/su2code/SU2/wiki/Inviscid-ONERA-M6. 

- Freestream Pressure = 101325.0 N/m2
- Freestream Temperature = 288.15 K
- Freestream Mach number = 0.8395
- Angle of attack (AoA) = 3.06 deg

The goal of this mesh adaptation is to accurately capture the typical "lambda" shock along the upper surface of the lifting wing, by creating anisotropic mesh elements along the shock's directions of anisotropy.

## Configuration file options

The key configuration file options are highlighted here:

```
% ------- MESH ADAPTATION PARAMETERS ------
%
% Desired mesh complexities
ADAP_COMPLEXITIES= (16000, 32000)
%
% Number of sub-iterations at each mesh complexity
ADAP_SUBITE= (3, 3)
%
% Use an initial solution? (YES or NO)
ADAP_RESTART= NO
% (if YES), name of the initial mesh
ADAP_INI_MESH_FILE= initial.meshb
% (if YES) name of the initial SU2 restart solution
ADAP_INI_RESTART_FILE= initial.solb
% (if YES) name of the initial sensor solution
ADAP_INI_SENSOR_FILE= initial_mach.solb
%
% Use a (fine) back mesh for surface reprojection? (YES or NO)
ADAP_BACK= YES
% If YES, specify the name of the back mesh
ADAP_BACK_NAME= m6_back
%
% Maximal edge sized allowed through the mesh adaptation
ADAP_HMAX= 0.0001
% Minimal edge size
ADAP_HMIN= 70
% Required mesh gradation
ADAP_HGRAD= 1.3
```

-  ADAP_COMPLEXITIES and ADAP_SUBITE : these two keywords define how many iterations of the mesh adaptation loop will be performed and at which mesh complexity. Here for instance, 3 iterations will be performed at mesh complexity $16\,000$ and 3 at 32000 (6 is then the total number of iterations). The mesh complexity  and is correlated to the number of nodes in the adapted mesh: the higher the complexity, the bigger the final mesh.
-  ADAP_RESTART : if set to YES, the algorithm will start from an initial mesh, restart solution, and sensor, whose names are specified using the keywords ADAP_INI_MESH_FILE, ADAP_INI_RESTART_FILE, and ADAP_INI_SENSOR_FILE, respectively. The restart solution is read by the SU2 to restart the simulation, and the sensor solution is the scalar solution on which the adaptation is based (here, the Mach number).
- ADAP_BACK : if set to YES, a mesh is used to reproject points onto the surface. The name of this mesh is given by ADAP_BACK_NAME, and must be fine enough for the projection to be accurate.
-  ADAP_HMAX, ADAP_HMIN and ADAP_HGRAD : define the maximal and minimum edge sizes of adapted meshes, as well as the required mesh gradation. Here for instance, an edge can not be more than 1.3 times as large as an edge of a neighboring element.

## Running the test case

To run the mesh adaptation, move to the directory containing the initial mesh (m6_ini.meshb) and the configuration file (adap_ONERAM6.cfg). Then, run the following command:

```
  $ python mesh_adaptation_amg.py -f adap_ONERAM6.cfg
```

Add "-n 20" if you want to run the CFD in parallel (20 cores).

This creates the ./ADAP directory that contains the following output files:

- ./initial_solution : a directory in which the initial solution was computed,
- AMG.i.C.job, SU2.i.C.job : the logs of AMG and SU2, i being the current iteration number and C being the corresponding mesh complexity, 
- ite.i.C.meshb : adapted mesh generated at iteration i and complexity C,
- ite.i.C.solb : sensor solution computed on ite.i.C.meshb,
- ite.i.C_restart.solb : corresponding restart solution,
- ite.i.C_history.dat : convergence history.

## Visualization

The adapted meshes are written in the Inria mesh format, about which information can be found here : [description of the .meshb format](https://www.rocq.inria.fr/gamma/gamma/Membres/CIPD/Loic.Marechal/Research/libMesh.html).

These meshes and their corresponding solutions can be visualized using Vizir, a free visualization application : [Download vizir](https://www.rocq.inria.fr/gamma/gamma/vizir/).

SU2 meshes will be added as outputs shortly.

## Results








