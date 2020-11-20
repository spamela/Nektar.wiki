Exploring Nektar++ for tokamak modelling within Excalibur project at CCFE...
For the GMSH Progress logs, see here: [GMSH-progress-logs](GMSH progress logs)

### Basic Info and Goals
Working within the Excalibur project, to explore capability of Nektar++ for tokamak modelling, particularly Nekmesh for 3D tokamak grids.<br/>
Main investigators are S.Pamela [stanislas.pamela@ukaea.uk] and E.Threlfall [ed.threlfall@ukaea.uk]<br/>
Main Excalibur contact: W.Arter [wayne.arter@ukaea.uk]<br/>
Main Nektar++ contact: D.Moxey [d.moxey@exeter.ac.uk] (Nekmesh expert)<br/>

### Installing Nektar++ as packaged version
To install packaged version, do

``` 
sudo echo "deb http://www.nektar.info/ubuntu-bionic bionic contrib" > /etc/apt/sources.list.d/nektar.list
sudo apt-get update
sudo apt-get install nektar++
``` 
Run the tutorials. Try changing the advection example with a vortex. In the file `ADR_conditions.xml`, change the boundary conditions to zero and the velocity conditions to a vortex

```
<BOUNDARYCONDITIONS>
  <REGION REF="0">
    <D VAR="u" VALUE="0.0" />
  </REGION>
  <REGION REF="1">
    <P VAR="u" VALUE="[3]" />
  </REGION>
  <REGION REF="2">
    <D VAR="u" VALUE="0.0" />
  </REGION>
  <REGION REF="3">
    <P VAR="u" VALUE="[1]" />
  </REGION>
</BOUNDARYCONDITIONS>
        
<FUNCTION NAME="AdvectionVelocity">
  <E VAR="Vx" VALUE="advx * (x^2 + y^2)^0.5 * sin(atan2(y,x))" />
  <E VAR="Vy" VALUE="-advx * (x^2 + y^2)^0.5 * cos(atan2(y,x))" />
</FUNCTION>
```
And also you can play with the accuracy by increasing the polynomial order of the spectral elements. Did up to p=20, but for that case, h-refinement is clearly needed.


### Installing Nektar++ on Ubuntu-bionic from source
Installed sequential Nektar++ on a VM on the STFC cloud, using Ubuntu-Bionic.<br/>
However, MPI version does not compile on VMs due to memory access (probably due to virtual nature of RAM on VMs).<br/>
Pre-requisite packages:

```
sudo apt-get install cmake flex libscotch-dev libboost-dev libblas-dev liblapack-dev
```
And then the basic instructions from the web-page work:

```
git clone http://gitlab.nektar.info/nektar/nektar.git nektar++
cd nektar++
mkdir build
cd build
cmake ../
make
make install
```

### Installing on Marconi-Cineca
MPI version compiles and runs fine on Marconi.<br/>
Modules required (eg. in your .bashrc and SLURM job.scripts).<br/>

```
module purge
module load profile/archive
module load gnuplot
module load intel/pe-xe-2018--binary intelmpi/2018--binary \
        mkl/2018--binary \
        zlib/1.2.8--gnu--6.1.0 \
        szip/2.1--gnu--6.1.0 \
        fftw \
        hdf5/1.8.18--intelmpi--2018--binary \
        lapack/3.8.0--intel--pe-xe-2018--binary \
        blas/3.8.0--intel--pe-xe-2018--binary \
        cmake \
        boost/1.66.0--intelmpi--2018--binary \
        petsc/3.8.3--intelmpi--2018--binary
```
You will also need to install Scotch before Nektar++, and export the path to be visible when compiling Nektar++:<br/>

```
export SCOTCH_HOME=/marconi_work/FUA34_ELM-UK/Nektar++/scotch_5.1
```
Note this require also the parallel Scotch version <code>ptscotch</code>.<br/>

Then, CMake command line before compiling inside your Nektar++ build directory:<br/>

```
git clone http://gitlab.nektar.info/nektar/nektar.git nektar++
cd nektar++/
mkdir build
cd build/
cmake -DNEKTAR_USE_MESHGEN=ON -DNEKTAR_USE_MPI=ON -DNEKTAR_USE_HDF5=ON -DCMAKE_C_COMPILER=mpiicc -DCMAKE_CXX_COMPILER=mpiicpc -DCMAKE_Fortran_COMPILER=mpiifort -DCMAKE_PREFIX_PATH=/cineca/prod/opt/libraries/zlib/1.2.8/gnu--6.1.0/lib/ ../
```

Compiling with threads: BE CAREFUL! Don't do a <code>make -j</code> without specifying the number of threads, this will piss off the HPC-support at Cineca, because Nektar++ takes about 1h to compile, and it slows down the login nodes. Do it with 3-4 threads max:<br/>

```
make -j 4
make -j 4 install
```

If you want verbose, you'll need to add the flag <code>VERBOSE=1</code> or <code>VERBOSE=2</code> when doing <code>make</code>.<br/>
Important note: there seems to be a file that causes issues when compiling:<br/>
<code>library/SolverUtils/Filters/FilterAeroForces.cpp</code><br/>
For some reason one of the loop variables is ill-defined, but I did not understand why.<br/>
The easy solution is to replace all j-loops<br/>
<code>for(j = 0; j < whatever; j++ )</code><br/>
with a well-declared j variable:<br/>
<code>for(int j = 0; j < whatever; j++ )</code><br/>
A properly modified file can be found here:<br/>
https://raw.githubusercontent.com/spamela/Nektar/master/FilterAeroForces.cpp<br/>

### Installed version on Marconi
The distribution of Nektar is available in Stan's project directory:

```
/marconi_work/FUA34_ELM-UK/Nektar++/nektar++/build/dist/
```

### Running in parallel
Be careful which case you try to run. For example, the Taylor-Green vortex tutorial doesn't run with MPI as it is, although that is what the tutorial says. In order to run in parallel, the solver used inside Nektar++ needs to use iterative methods, the direct solver being too demanding for most cases. This means you need to comment/remove the solver line that asks for a direct solver, ie. change:

```
            <I PROPERTY="GlobalSysSoln"         VALUE="DirectMultiLevelStaticCond" />
```
to

```
       <!-- <I PROPERTY="GlobalSysSoln"         VALUE="DirectMultiLevelStaticCond" /> -->
```

Example SLURM script to send a job (here for the Taylor-Green vortex):

```
#!/bin/bash --login

# --- PBS job options (name, compute nodes, job time)
#PBS -N JOREK

# --- select_max=167 
#PBS -l select=1:ncpus=1:mpiprocs=48

# --- memory per node mem_max=123GB
# #PBS -l mem=64

# --- Walltime max 24h
#PBS -l walltime=01:59:00

# --- Replace [budget code] below with your project code (e.g. t01)
#PBS -A FUA34_ELM-UK

# --- Queue (debug, production, or big-production)
#SBATCH --partition=skl_fua_dbg
# #SBATCH --partition=skl_fua_prod
# #SBATCH --qos=skl_qos_fuabprod

### Set environment
module purge
module load profile/archive
module load gnuplot
module load intel/pe-xe-2018--binary intelmpi/2018--binary \
        mkl/2018--binary \
        zlib/1.2.8--gnu--6.1.0 \
        szip/2.1--gnu--6.1.0 \
        fftw \
        hdf5/1.8.18--intelmpi--2018--binary \
        lapack/3.8.0--intel--pe-xe-2018--binary \
        blas/3.8.0--intel--pe-xe-2018--binary \
        cmake \
        boost/1.66.0--intelmpi--2018--binary

export SCOTCH_HOME=/marconi_work/FUA34_ELM-UK/Nektar++/scotch_5.1
export OMP_NUM_THREADS=1

# Launch the parallel job
mpirun /marconi_work/FUA34_ELM-UK/Nektar++/nektar++/build/dist/bin/IncNavierStokesSolver TGV64_mesh.xml TGV64_conditions.xml > output_file
```