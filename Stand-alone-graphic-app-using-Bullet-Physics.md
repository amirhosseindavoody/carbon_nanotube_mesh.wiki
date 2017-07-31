# Bullet Physics Version:
I am using bullet physics v.3 and the example files included with it as a starting point.

# Steps:
1. Compile Bullet Physics using the instructions in the software page or provided in Overview page of this wiki.
2. Take the example file **main_opengl_single_example.cpp** from the directory **BulletHome/examples/StandaloneMain** and put it in your custom project folder say **MyProject**.
3. Take one of the example files from another example directory. Here I take **BasicExample.cpp** and **BasicExample.h** from directory **BulletHome/examples/BasicDemo**. Now put it in **MyProject** directory.
4. In **main_opengl_single_example.cpp** add the following line in the include section:
```c++
    #include "BasicExample.h"
```
5. Change the following line in **main_opengl_single_example.cpp**
```c++
    example = StandaloneExampleCreateFunc(options);
```
to
```c++
    example = BasicExampleCreateFunc(options);
```

6. Make sure to correct the address for include files such as **CommonExampleInterface.h**, **CommonGUIHelperInterface.h**, **SimpleOpenGL3App.h**, and **OpenGLGuiHelper.h**.

7. Now, we are ready to compile the project and link Bullet to our custom project. I used the following lines in a make file

``` make
CC=g++

CFLAGS = -I/MyProject/ -std=c++17

LFLAGS =  -std=c++17
LFLAGS += -pthread -lstdc++fs

LFLAGS += /BulletHome/bin/libBullet3Common_gmake_x64_release.a
LFLAGS += /BulletHome/bin/libBulletCollision_gmake_x64_release.a
LFLAGS += /BulletHome/bin/libBulletDynamics_gmake_x64_release.a
LFLAGS += /BulletHome/bin/libBulletExampleBrowserLib_gmake_x64_release.a
LFLAGS += /BulletHome/bin/libLinearMath_gmake_x64_release.a
LFLAGS += /BulletHome/bin/libOpenGL_Window_gmake_x64_release.a

LFLAGS += -ldl

SRCDIR = ./
OBJDIR = ./obj
HOMDIR = .

object:
	@echo
	@mkdir -p $(OBJDIR)
	$(CC) $(CFLAGS) -c $(SRCDIR)/*.cpp
	@mv -f ./*.o $(OBJDIR)

# When using flags -Wl,--start-group and -Wl,--end-group the compiler resolves dependencies between libraries by going through the libraries multiple times.
# These flags could have severe performance issues in compilation time.

main: object
	@echo
	$(CC) -o $@.exe $(OBJDIR)/*.o -Wl,--start-group $(LFLAGS) -Wl,--end-group
	@echo
```