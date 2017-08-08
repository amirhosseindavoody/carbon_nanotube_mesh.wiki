# Introduction

This piece of software uses the Bullet Physics library to create a 3D mesh of carbon nanotubes. The idea is to let the carbon nanotubes (CNTs) fall on top of each other like a soupe of noodles.

# Operating system
I use the ubuntu operating system and use Makefiles for compiling the software. This the compilation should be simple and pretty much general.

# Structure

The following directories and files exist in the repository:

* **bullet3-master.zip**: this is the source of BulletPhysics library. It needs to be extracted and compiled in the Home folder of the user.

* **src directory**: this folder contains the custom source files that sets up the physical simulation setup, i.e. creating a bunch of noodles (CNTs) that will fall into a bowl (container) and form the film.

* The **main.cpp** file in src directory is a modified copy of main_opengl_single_example.cpp in bullet3-master/examples/StandAloneMain directory.

# Requirements
**OpenGL library** needs to be installed in the operating system in order to compile the Bullet Physics library and visualize the result of the simulation.

In ubuntu 16.04, I used the following commands:
```terminal
sudo apt-get install freeglut3-dev
```

Make sure **cmake** (https://cmake.org) is installed
```terminal
sudo apt-get install cmake
```

# Compiling Bullet Physics
Go into the directory that Bullet Physics source code is extracted. In a terminal type:

```
./build_cmake_pybullet_double.sh
```
This script will invoke cmake and build in the build_cmake directory. You can find pybullet in Bullet/examples/pybullet. The BulletExampleBrowser binary will be in Bullet/examples/ExampleBrowser.

Then we build Bullet using premake. There are premake executables in the build3 folder. Depending on your system (Linux 32bit, 64bit or Mac OSX) use one of the following lines Using premake:
```
cd build3
./premake4_linux gmake --double
./premake4_linux64 gmake --double
./premake4_osx gmake --double --enable_pybullet
```

Then in the same directory type:
```
cd gmake
make
```

Note that on Linux, you need to use cmake to build pybullet, since the compiler has issues of mixing shared and static libraries.

### After the compilation the compiled files (with .a extension) from both the original Bullet Physics library and OpenGL helper library and ExampleBrowser helper classes would be in the BulletPhysicsDirectory/bin. There will also be executable files for ExampleBrowser in the same library as well. ###