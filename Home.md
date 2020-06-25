Work-logs for Stan's Nektar++ exploration...

### Installing Nektar++
Tried installing on Marconi-Cineca, but does not work.<br/>
Seems to be missing some libraries for compilers.<br/>
Need to get to grips with CMake a bit more to solve the issue.

<br/>
Installed on a VM on the STFC cloud, using Ubuntu-Bionic.<br/>
Don't follow all the steps from the Nektar++ manual, some of them are unnecessary and broken.<br/>
To install, do

``` 
sudo echo "deb http://www.nektar.info/ubuntu-bionic bionic contrib" > /etc/apt/sources.list.d/nektar.list
sudo apt-get update
sudo apt-get install nektar++
``` 
Running the tutorials is fun. Try changing the advection example with a vortex. In the file `ADR_conditions.xml`, change the boundary conditions to zero and the velocity conditions to a vortex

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
And also you can play with the accuracy by increasing the polynomial order of the spectral elements (did up to 20).


### Installing Nektar++ on Ubuntu-bionic from source
Instead of Marconi, installed on a Ubuntu VM at STFC.<br/>
Pre-requisite packages:

```
sudo apt-get install cmake flex libscotch-dev libboost-dev libblas-dev liblapack-dev
```
And then the basic instructions from the web-page work!

```
git clone http://gitlab.nektar.info/nektar/nektar.git nektar++
cd nektar++
mkdir build
cd build
cmake ../
make
make install
```
Did the vortex test above and it works fine.
