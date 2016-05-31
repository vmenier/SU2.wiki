## Goal

Upon completion of this tutorial, the user will be familiar with performing an anisotropic mesh adaptation of the flow around a 3D geometry. This simple wedge geometry makes it possible to generate small meshes and thus to run the whole adaptive process rapidly on a laptop.s

## Resources

To be able to run this tutorial, one must have the SU2 version that embeds the mesh adaptation script installed. Information on how to download and install this version are provided on the [[Mesh Adaptation]] page.

The files necessary to run the 3D wedge case can be found in /Path/to/SU2/TestCases/mesh_adaptation/3D_WEDGE/.

They include:
- adap_wedge.cfg : SU2 input file, 
- wedge.meshb : initial (coarse) mesh of the 3D wedge geometry, 
- initial_restart.solb (optional) : initial restart solution computed on initial.meshb, 
- initial_mach.solb (optional) : initial mach number, which is used as the sensor for the mesh adaptation process.

## Problem setup

This example uses the geometry and the flow conditions of the [[Inviscid Supersonic Wedge]] case. 

- Freestream Pressure = 100000 Pa
- Freestream Temperature = 300 K
- Freestream Mach number = 2.0
- Angle of attack (AoA) = 0.0 deg

This mesh adaptation is based on the Mach number in order to accurately capture the oblique shock that is caused by a discontinuity of the lower wall.

The 3D mesh used here is the extruded version of the one used for the 2D [[Inviscid Supersonic Wedge]] case. 

## Configuration file options

The key configuration file options are highlighted here:

```
% ------- MESH ADAPTATION PARAMETERS ------
%
% Desired mesh complexities
ADAP_COMPLEXITIES= (1500)
%
% Number of sub-iterations at each mesh complexity
ADAP_SUBITE= (3)
%
% Use an initial solution? (YES or NO)
ADAP_RESTART= NO
% (if YES), name of the initial mesh
ADAP_INI_MESH_FILE= initial.meshb
% (if YES) name of the initial SU2 restart solution
ADAP_INI_RESTART_FILE= initial_restart.solb
% (if YES) name of the initial sensor solution
ADAP_INI_SENSOR_FILE= initial_mach.solb
%
% Use a (fine) back mesh for surface reprojection? (YES or NO)
ADAP_BACK= NO
% If YES, specify the name of the back mesh
%ADAP_BACK_NAME= None
%
% Maximal edge sized allowed through the mesh adaptation
ADAP_HMAX= 0.4
% Minimal edge size
ADAP_HMIN= 0.000001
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

Using this configuration file, three adapted meshes are generated at a mesh complexity of 1500, which corresponds approximately to generating meshes containing around 10000 vertices.

A summary of the meshes generated is presented in Table 1. Views of the couple mesh/solution for different stages of the algorithm are shown in Figures 1 to 6. 

Iteration | Complexity |  Number of vertices
--- | --- | ---
Initial mesh | na | 11250
1 | 1500 | 6515
2 | 1500 | 7145
3 | 1500 | 10561

Table (1): Summary of the meshes generated throughout the adaptive process.

![Adap. Initial Mach](http://web.stanford.edu/~menier/su2_wiki/wedge_initial_mesh.png)

Figure (1): Initial mesh.

![Adap. Initial Mach](http://web.stanford.edu/~menier/su2_wiki/wedge_initial_mach.png)

Figure (2): Mach number on the initial mesh.

![Adap. Mach iteration 1](http://web.stanford.edu/~menier/su2_wiki/wedge_ite1_mesh.png)

Figure (3): Adapted mesh after the first adaptative iteration.

![Adap. Mach iteration 1](http://web.stanford.edu/~menier/su2_wiki/wedge_ite1_sol.png)

Figure (4): Mach number after the first adaptative iteration.

![Adap. Mach iteration 3](http://web.stanford.edu/~menier/su2_wiki/wedge_ite3_mesh.png)

Figure (5): Adapted mesh after 3 adaptative iterations.

![Adap. Mach iteration 3](http://web.stanford.edu/~menier/su2_wiki/wedge_ite3_mach.png)

Figure (6): Mach number after 3 adaptative iterations.
