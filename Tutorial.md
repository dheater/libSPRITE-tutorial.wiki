#Motivation
This tutorial will walk you through some of the basics of building an application using [libSPRITE](https://github.com/nasa/libSPRITE).

[libSPRITE](https://github.com/nasa/libSPRITE) provides for scheduling and deterministic data routing for multi-tasking applications on POSIX compliant operating systems. It also allows you to configure and control applications using the [Lua](www.lua.org) scripting language.

[libSPRITE](https://github.com/nasa/libSPRITE) hides some of the complexity of building multi-threaded applications and attempts to reduce the errors and indeterminism associated with concurrent programming. Especially when running on multi-core machines.

#Prereqisites
* A C++ compiler
* CMake
* Lua development tools
* Download and install [libSPRITE](https://github.com/nasa/libSPRITE).

#Hello World!
## Step 1
A good first step is to build a simple, straight forward application that prints "Hello World!"

Create a file called `sprite_main.cpp`. For this first step, we are not going to use the SCALE Lua interface. We will stick with straight C/C++.

Start by creating a directory called `task`. This is where we will put source code for SRTX tasks. The write the following two source files.

Hello.hpp
