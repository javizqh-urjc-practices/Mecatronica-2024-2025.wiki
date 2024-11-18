In the first session we just installed IceStudio and check if the installation was succesful. For me I needed to install the python enviroment package for python 3.12 because the older one I had was not working well. After installing that and using the IceStudio AppImage I was able to get it working,because the deb version kept crashing. 

The FPGA that we are using is the Alhambra II.

PICTURE HERE

After some tweaking I downloaded the appropriate board in IceStudio an used one of the examples to check if it worked.

To finish this first session I downloaded the [ICM](https://pypi.org/project/icm/) tool (Icestudio Collection Manager) and use this to download all extra packages that we will use in IceStudio with the next command:
```bash
icm install iceWires iceIO iceGates iceMux iceCoders iceFF iceRegs Collection-Jedi
```

In the next session we started doing challenges to see how to develop in IceStudio.

## Challenges session 14

