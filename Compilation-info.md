# Compilation Info

Follow the steps below to compile the Pugvania project. 

## 1. Clone the Repository

Install [Git](https://git-scm.com/) on your computer navigate to the folder where you want to clone the repository. Open Git Bash in this folder (Windows: right-click inside the folder and choose *Git Bash Here*). Use the following command: 

    git clone git@github.com:JellevanCampen/pugvania.git

>This will create a local copy of all the files in this repository on your computer. 

## 2. Download the Required External Dependencies

>The Pugvania project makes use of the following external dependencies, that are not included in the repository. To be able to compile the Pugvania project, download these to your computer and specify their location through environment variables. 

### Boost 

Download [Boost](http://www.boost.org/) and specify its root directory using environment variable 'BOOST_ROOT' **(note1)**. 

>Boost is a large library that contains a large variety of functionality for C++ programming. It is used throughout the Pugvania project.

### GLFW

Download [GLFW](http://www.glfw.org/) and specify its root directory using environment variable 'GLFW_ROOT' **(note1)**.

>GLFW is a library that handles window management, input management and graphics rendering using OpenGL. It is a platform independent library.

***

>We choose not to include large dependencies in the repository, to retain a small repository size.

>**(note1)** To set an environment variable on Windows, navigate to your *Control Panel* and choose *System and Security* followed by *System*. In the left-hand menu click *Advanced system settings* and click *Environment Variables...* under the *Advanced* tab. Add a new system variable (or user variable). For the variable name, choose the names indicated above (e.g. 'BOOST_ROOT') and for the path choose the folder where you stored the dependency (e.g.  *C:/programming/boost_1_63_0*). Click *Okay* in the opened dialogue windows to apply the settings. 

## 3. Create a Project for your Development Environment using CMake

Install [CMake](https://cmake.org/) on your computer. Open the CMake GUI and specify the source code directory (e.g. *C:/projects/pugvania/code*). Specify the build directory, we recommend an out-of-source build — i.e. the build directory is outside of the source directory (e.g. *C:/projects/pugvania/build*). Click *Configure* and choose your development environment (e.g. *Visual Studio 2015*). Verify no fatal errors are reported by CMake (displayed as red error messages in the CMake GUI). Click *Generate*. This will create a project for your IDE, that you can open using *Open Project*. 

>We use CMake to make the Pugvania project platform- and IDE-independent. 