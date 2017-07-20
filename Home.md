Welcome to the UnityProject wiki!

**_General Setup Notes._**

**Hardcoded Paths**

There are many hard coded paths which have to be updated to make work on a new machine

1. RenderingPlugin/VideoCap.cpp : filename_img and filename_pos
2. OpenCV for Rendering Plugin : The Visual Studio Project Settings must be changed
3. ZEDMaterialRaycast.cs : m_pythonExePath, m_pythonFilePath, m_pythonWorkingDir, m_colImageOutputPath, m_matImageOutputPath
4. ml/infer.py : sys.path.append has hardcoded path to the caffe python folder. You must use this version of infer.py as it expects arguments when called from the command line now
5. ml : the infer.py still expects the local files to run the full Machine Learning e.g. _iter_50000.caffemodel and deploy.prototext but this isn't included on github as files are massive.

**Other Dependencies**

_When installing and building the caffe system on windows_

pip install Pillow

just install the precompiled numpy and scipy from here:
http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy

install 

http://aka.ms/vcpython27

add stdint.h to fix compile issue as vcpython27 doesn't have it

https://stackoverflow.com/questions/44865576/python-scikit-image-install-failing-using-pip

pip install -U scikit-image.

pip install protobuf

**Building ZED_ExportPositionAndFrames**

ZED SDk must be installed

read the README.md in the folder, as it shows how to use CMAKE to build it

P.S. Press Q to exit the program

_**Running Stuff In Unity**_

ManagerSystems game object has the GameController script.

CameraSystemENnum can be cahanged to be either the mesh pre process system (which reads in mesh, text files and pngs) or ZED Realtime.

ZED Realtime is requires the caffe lib to be built if you want the machine learning script to work which have to be triggered from the UI.

Currently the only indication that the Machine Learning has finished is that the command line will say ML FINISHED.