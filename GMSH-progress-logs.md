# Progress Logs of GMSH exploration

First, install gmsh.<br/>
Packaged version on Ubuntu-18.04 is too old, you need version-4 at least, available on Ubuntu-20.04.<br/>
Packaged version on Ubuntu-20.04 is clearly broken with missing libraries.<br/>
I just love starting with broken software...<br/>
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

