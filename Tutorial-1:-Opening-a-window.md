
* [Introduction](#introduction)
* [Prerequisites](#prerequisites)
* [Forget Everything](#forget-everything)
* [Building the tutorials](#building-the-tutorials)
  * Building on Windows
  * Building on Linux
  * Building on Mac
  * Note for Code::Blocks
*  Running the tutorials
*  How to follow these tutorials
*  Opening a window


# Introduction

Welcome to the first tutorial!

Before jumping into OpenGL, you will first learn how to build the code that goes with each tutorial, how to run it, and most importantly, how to play with the code yourself.

# Prerequisites

No special prerequisite is needed to follow these tutorials. Experience with any programming langage ( C, Java, Lisp, Javascript, whatever ) is better to fully understand the code, but not needed ; it will merely be more complicated to learn two things at the same time.

All tutorials are written in “C#” : Lots of effort has been made to make the code as simple as possible. No templates or classes. This way, you will be able to understand everything even if you only know Java.

# Forget Everything

You don’t have to know anything, but you have to forget everything you know about OpenGL.
If you know about something that looks like glBegin(), forget it. Here you will learn modern OpenGL (OpenGL 3 and 4) , and most online tutorials teach “old” OpenGL (OpenGL 1 and 2). So forget everything you might know before your brain melts from the mix.

# Building the tutorials

All tutorials can be built on Windows, Linux and Mac. For all these platforms, the procedure is roughly the same :

*  update your drivers !! doooo it. You’ve been warned.
*  Download a compiler, if you don’t already have one.
*  Install CMake
*  Download the source code of the tutorials
*  Generate a project using CMake
*  Build the project
*  Play with the samples !
*  Detailed procedures will now be given for each platform. Adaptations may be required. If unsure, read the instruction for Windows and try to adapt them.