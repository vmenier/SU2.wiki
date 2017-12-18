## Resources

To run this tutorial, one needs to download a custom version of SU2, which includes the python script that is used to run the adaptive algorithm mesh_adaptation_amg.py, as well as updated IOs functions to interface with AMG.

This custom version of SU2 can be downloaded from github using the following commands:

```
  $ git clone https://github.com/vmenier/SU2.git
  $ cd SU2
  $ git checkout darpa
```

Then, instructions on how to build the code from source are provided on the [[Download]] and [[Installation]] pages.

Also, one needs to have a compiled version of AMG installed, and the $PATH variable set adequately:

```
  $ export PATH=$PATH:/path/to/AMG/executable
```


## Visualization

The adapted meshes are written in the Inria mesh format, about which information can be found here : [description of the .meshb format](https://github.com/vmenier/libMeshb).

These meshes and their corresponding solutions can be visualized using Vizir, a free visualization application : [Download vizir](http://pages.saclay.inria.fr/adrien.loseille/index.php?page=softwares).

