Work-logs for Stan's Nektar++ exploration...

### Installing Nektar++
Tried installing on Marconi-Cineca, but does not work.<br/>
Seems to be missing some libraries for compilers.<br/>
Need to get to grips with CMake a bit more to solve the issue.

<br/>
Installed on a VM on the STFC cloud, using Ubuntu-Bionic.<br/>
Don't follow all the steps from the Nektar++ manual, some of them are unnecessary and broken.<br/>
```
git clone https://github.com/spamela/ALC_IRIS.git
cd ALC_IRIS/VVeb.UQ/
```

To install, do
``` 
sudo echo "deb http://www.nektar.info/ubuntu-bionic bionic contrib" > /etc/apt/sources.list.d/nektar.list
sudo apt-get update
sudo apt-get install nektar++
``` 

