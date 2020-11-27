# Progress Logs of GMSH exploration

First, install gmsh.<br/>
Packaged version on Ubuntu-18.04 is too old, you need version-4 at least, available on Ubuntu-20.04.<br/>
Packaged version on Ubuntu-20.04 is clearly broken with missing libraries.<br/>
Trying from source works:
```
wget https://gmsh.info/src/gmsh-4.7.1-source.tgz
tar -xvzf gmsh-4.7.1-source.tgz
cd gmsh-4.7.1-source
mkdir install build
cd build
cmake ../ -DCMAKE_INSTALL_PREFIX=/location/of/gmsh-4.7.1-source/install
make
make install
```

Once you have this, tutorials from GMSH are very useful to understand how grids are built:<br/>
https://gitlab.onelab.info/gmsh/gmsh/-/tree/master/tutorial <br/>


# Building a mesh for ITER
You can find an easy example of a geometry in the two files
https://github.com/spamela/Nektar/blob/master/iter_with_square.geo<br/>
https://github.com/spamela/Nektar/blob/master/iter_with_surfaces.geo<br/>
which you can build using the commands
```
gmsh iter_with_surfaces.geo -2 -o iter_grid.msh
gmsh iter_with_surfaces.geo -2 -o iter_grid.vtk
```
which gives the following when viewed in vtk:<br/>
<img src="https://github.com/spamela/Nektar/blob/master/iter_gmsh.png" width="400">


# Auto-generation scripts
Developed some scripts to automatically generate a gmsh <code>.geo</code> file based on an input EQDSK file.<br/>
This can be done with the files:<br/>
https://github.com/spamela/Nektar/blob/master/convert_eqdsk2gmsh.py<br/>
https://github.com/spamela/Nektar/blob/master/iter.eqdsk<br/>
https://github.com/spamela/Nektar/blob/master/jet.eqdsk<br/>
https://github.com/spamela/Nektar/blob/master/mast-u.eqdsk<br/>
by running, for example
```
./convert_eqdsk2gmsh.py mast-u.eqdsk mast-u.geo
gmsh mast-u.geo -2 -o mast-u.msh
gmsh mast-u.geo -2 -o mast-u.vtk
```
The resulting <code>.vtk</code> files should give something like this in Paraview<br/>
<img src="https://github.com/spamela/Nektar/blob/master/mast_jet_iter_gmsh.png" width="700">
<br/>
There are a few input parameters that are, at the moment, just hard-coded in the <code>convert_eqdsk2gmsh.py</code> script, for example:<br/>
- the spatial resolution of the three regions of the SOL, the separatrix, and the core plasma<br/>
- the location of the limit between the core plasma and the edge plasma<br/>
but these can eventually easily be extracted once these scripts are generalised to give the user more flexibility...

