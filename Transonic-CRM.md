## Goals

This tutorial shows an example of how to perform an anisotropic mesh adaptation of the flow around an aircraft geometry.

## Resources

To be able to run this tutorial, one must have the SU2 version that embeds the mesh adaptation script installed. Information on how to download and install this version are provided on the [[Mesh Adaptation]] page.

The files necessary to run the 3D wedge case can be downloaded here : [Download Onera M6 wing case](http://web.stanford.edu/~menier/mesh_adaptation_tuto/ONERAM6.tar.gz.Xb2MXkX).

They include:
- adap_euler_CRM.cfg : SU2 input file, 
- CRM.meshb : initial mesh, 
- CRM_restart.solb (optional) : initial restart solution computed on initial.meshb, 
- CRM_mach.solb (optional) : initial mach number, which is used as the sensor for the mesh adaptation process,
- CRM_back.meshb and CRM_back.solb (optional) : a surface mesh and metric used for surface re-projection.


## Problem setup

The flow conditions used are the following: 

- Freestream Pressure = 101325.0 N/m2
- Freestream Temperature = 310.928 K
- Freestream Mach number =  0.85
- Angle of attack (AoA) = 2.133 deg

The goal of this mesh adaptation is to accurately capture the shocks along the upper surface of the lifting wing, by creating anisotropic mesh elements along the shock's directions of anisotropy.
The Mach number is used as the sensor for this mesh adaptation.

## Configuration file options

The key configuration file options are highlighted here:

```
% ------- MESH ADAPTATION PARAMETERS ------
%
% Desired mesh complexities
ADAP_COMPLEXITIES= (320000, 640000)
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
ADAP_BACK_NAME= CRM_back
%
% Maximal edge sized allowed through the mesh adaptation
ADAP_HMAX= 70
% Minimal edge size
ADAP_HMIN= 0.00001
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
  $ python mesh_adaptation_amg.py -f adap_euler_CRM.cfg 
```

Due to the relatively high complexity of this case, it is recommended to run the CFD in parallel. To do so, add "-n 20" to use 20 cores for instance.

This creates the ./ADAP directory that contains the following output files:

- ./initial_solution : a directory in which the initial solution was computed,
- AMG.i.C.job, SU2.i.C.job : the logs of AMG and SU2, i being the current iteration number and C being the corresponding mesh complexity, 
- ite.i.C.meshb : adapted mesh generated at iteration i and complexity C,
- ite.i.C.solb : sensor solution computed on ite.i.C.meshb,
- ite.i.C_restart.solb : corresponding restart solution,
- ite.i.C_history.dat : convergence history.

## Results

Iteration | Complexity |  Number of vertices
--- | --- | ---
Initial mesh | na | 841179
1 | 320000 | 848937
2 | 320000 | 1022117
3 | 320000 | 1169692
4 | 640000 | 2126739
5 | 640000 | 2632096
6 | 640000 | 3019832


![Adap. Initial domain](http://web.stanford.edu/~menier/su2_wiki/CRM_ini_wake_vol.png)

Figure (1): Cut in the volume of the initial mesh.

![Adap. Initial surface](http://web.stanford.edu/~menier/su2_wiki/CRM_ini_wing_mesh.png)

Figure (2): Initial surface mesh of the wing.

![Adap. Mach](http://web.stanford.edu/~menier/su2_wiki/CRM_ini_wing_mach.png)

Figure (3): Initial Mach number.

![Adap. Initial domain](http://web.stanford.edu/~menier/su2_wiki/CRM_ite6_wake_vol.png)

Figure (4): Cut in the volume of the final mesh.

![Adap. Initial surface](http://web.stanford.edu/~menier/su2_wiki/CRM_ite6_wing_mesh.png)

Figure (5): Final surface mesh of the wing.

![Adap. Mach](http://web.stanford.edu/~menier/su2_wiki/CRM_ite6_wing_mach.png)

Figure (6): Final Mach number.


![Adap. Mach](http://web.stanford.edu/~menier/su2_wiki/CRM_clip_2.png)

Figure (7): Final wake.

![Adap. Mach](http://web.stanford.edu/~menier/su2_wiki/CRM_clip_3.png)

Figure (8): Perpendicular cuts in the final mesh.