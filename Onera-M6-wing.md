## Goals

Upon completion of this tutorial, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry. Geometrical complexity is added compared to the [[3D wedge]] case.

## Resources

To be able to run this tutorial, one must have the SU2 version that embeds the mesh adaptation script installed. Information on how to download and install this version are provided on the [[Mesh Adaptation]] page.

The files necessary to run the 3D wedge case can be downloaded here : [Download Onera M6 wing case](http://web.stanford.edu/~menier/mesh_adaptation_tuto/ONERAM6.tar.gz.Xb2MXkX).

They include:
- adap_ONERAM6.cfg : SU2 input file, 
- wedge.meshb : initial (coarse) mesh of the 3D wedge geometry, 
- initial_restart.solb (optional) : initial restart solution computed on initial.meshb, 
- initial_mach.solb (optional) : initial mach number, which is used as the sensor for the mesh adaptation process,
- m6_back.meshb and m6_back.solb : a surface mesh and metric used for surface re-projection.

## Problem setup

This example uses the geometry and the flow conditions of the [[Inviscid ONERA M6]] case. 

- Freestream Pressure = 101325.0 N/m2
- Freestream Temperature = 288.15 K
- Freestream Mach number = 0.8395
- Angle of attack (AoA) = 3.06 deg

The goal of this mesh adaptation is to accurately capture the typical "lambda" shock along the upper surface of the lifting wing, by creating anisotropic mesh elements along the shock's directions of anisotropy.
The Mach number is used as the sensor for the mesh adaptation.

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

## Results

Using this configuration file, 6 adapted meshes are generated at mesh complexities 16000 or 32000. A summary of the meshes generated is presented in Table 1. Views of the couple mesh/solution for different stages of the algorithm are shown in Figures 1 to 8. 

Iteration | Complexity |  Number of vertices
--- | --- | ---
Initial mesh | na | 29410
1 | 16000 | 44215
2 | 16000 | 53090
3 | 16000 | 58353
4 | 32000 | 101219
5 | 32000 | 120808
6 | 32000 | 135983


![Adap. Initial Domain](http://web.stanford.edu/~menier/su2_wiki/m6_ini_domain.png)

Figure (1): Large view of the initial mesh.

![Adap. Initial wing mesh](http://web.stanford.edu/~menier/su2_wiki/m6_ini_wing_mesh.png)

Figure (2): Initial surface mesh of the wing.

![Adap. Initial Mach](http://web.stanford.edu/~menier/su2_wiki/m6_ini_wing_mach.png)

Figure (3): Initial Mach number.

![Ite 1 wing](http://web.stanford.edu/~menier/su2_wiki/m6_ite1_wing_mesh.png)

Figure (4): Surface mesh of the wing after the first adaptive iteration.

![Ite 1 mach](http://web.stanford.edu/~menier/su2_wiki/m6_ite1_wing_mach.png)

Figure (5): Mach number after the first adaptive iteration.

![Ite 6 dom](http://web.stanford.edu/~menier/su2_wiki/m6_ite6_domain.png)

Figure (6): Surface mesh of the domain after adaptive iteration 6.

![Ite 6 wing](http://web.stanford.edu/~menier/su2_wiki/m6_ite6_wing_mesh.png)

Figure (7): Surface mesh of the wing after adaptive iteration 6.

![Ite 6 mach](http://web.stanford.edu/~menier/su2_wiki/m6_ite6_wing_mach.png)

Figure (8): Mach number after adaptive iteration 6.