
* [Introduction](#introduction)
* [Prerequisites](#prerequisites)
  * [OpenTK 1.1](#opentk-11)
  * [Visual Studio](#visual-studio)
* [Forget Everything](#forget-everything)
* [Building the tutorials](#building-the-tutorials)
  * [Building on Windows](#building-on-windows)
  * ~~Building on Linux~~
  * ~~Building on Mac~~
*  [Running the tutorials](#running-the-tutorials)
*  [How to follow these tutorials](#how-to-follow-these-tutorials)
*  [Starting from scratch](#starting-from-scratch)
*  [Opening a window](#opening-a-window)


# Introduction

Welcome to the first tutorial!

Before jumping into OpenGL, you will first learn how to build the code that goes with each tutorial, how to run it, and most importantly, how to play with the code yourself.

# Prerequisites

## OpenTK 1.1

This is a wrapper for .NET to give you access to all the OpenGL commands. You can grab it from [here](http://www.opentk.com/).

## Visual Studio

This series will use Visual Studio 2013 Community Edition which can be found [here](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx). Visual Studio 2010 or later should also work without any changes.

## Experience

Experience with any programming language ( C, Java, Lisp, Javascript, whatever ) is better to fully understand the code, but not needed ; it will merely be more complicated to learn two things at the same time.

All tutorials are written in “C#” : Lots of effort has been made to make the code as simple as possible. No templates or classes. This way, you will be able to understand everything even if you only know Java.

# Forget Everything

You don’t have to know anything, but you have to forget everything you know about OpenGL.
If you know about something that looks like glBegin(), forget it. Here you will learn modern OpenGL (OpenGL 3 and 4) , and most online tutorials teach “old” OpenGL (OpenGL 1 and 2). So forget everything you might know before your brain melts from the mix.

# Building the tutorials

All tutorials can be built on Windows ~~, Linux, and MAC~~:

1.  Update your drivers !! doooo it. You’ve been warned.
2.  Download visual studio express or community edition
3.  Download the source code of the tutorials
4.  Build the project
5.  Play with the samples !

## Building on Windows

Follow these steps if you would like to checkout the completed source code and to play with each tutorial. We will be building this repository based on the tutorials.

1.  Updating your drivers should be easy. Just go to NVIDIA’s or AMD’s website and download the drivers. If unsure about your GPU model : Control Panel -> System and Security -> System -> Device Manager -> Display adapter. If you have an integrated Intel GPU, drivers are usually provided by your OEM (Dell, HP, …).
2.  We suggest using Visual Studio 2010+ Express as a compiler. You can download it for free here.
3.  Check out the source code, for instance in `C:\Users\XYZ\Projects\OpenGLTutorials\`.
4.  Open `C:\Users\XYZ\Projects\OpenGLTutorials\`. You will see a `OpenGLTutorials.sln` file : open it with Visual Studio.
5.  In the Build menu, click Build All. Hopefuly no error occurs.
6.  Set playground as the default start up project by right clicking it and selecting the option.
7.  Press F5 to run the project
![sample screen](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/empty_window.png)
You will see an empty window like this and can press escape to quit.

## ~~Building on Linux~~

## ~~Building on MAC~~

# Running the tutorials

You can run the tutorials directly from the directory : simply double-click on the executable. If you like command line best, cd to the right directory.

You can also run the tutorials from the IDE by right clicking a project and selecting it as the start up project.

# How to follow these tutorials

Each tutorial comes with its source code and data, which can be found in tutorialXX/. However, you will never modify these projects : they are for reference only. Open playground/playground.cpp, and tweak this file instead. Torture it in any way you like. If you are lost, simply cut’n paste any tutorial in it, and everything should be back to normal.

We will provide snippets of code all along the tutorials. Don’t hesitate to cut’n paste them directly in the playground while you’re reading : experimentation is good. Avoid simply reading the finished code, you won’t learn a lot this way. Even with simple cut’n pasting, you’ll get your boatload of problems.

# Starting from scratch

1.  First thing you want to do is open up Visual Studio.
2.  Next go to `File` -> `New` -> `Project`
3.  Select a Visual C# Console Application
4.  For the `Name` you can put `T1 - Opening a window`
5.  For the location you can set it where ever you like, the default should be `c:\users\<YOUR_USER>\documents\visual studio 2013\Projects\` which is what we will use
6.  Check `Create directory for solution`
7.  For the solution name, we will set it to `OpenGLTutorials`
8.  Last we need to add a reference to OpenTK to our project, you will have to do this every time you start a new tutorial, so remember these steps.
  1.  Right click `References` under `T1 - Opening a window` and select `Add Reference`
  2.  Next you want to make sure that `Assemblie` -> `Framework` is selected and in the search assemblies on the right, type `opentk`. Note: If there is more than one listed, take the latest 1.1 version, for example, mine is `File Version: 1.1.1664.6217`
  3.  Check the correct `OpenTK` entry and click `OK`
9.  You are now ready for your first tutorial

# Opening a window

Finally ! OpenGL code !
Well, not really. All tutorials show you the “low level” way to do things, so that you can see that no magic happens.

Ok, let’s go. First we need to open up `program.cs` and set the correct `using` statements, they should look like this.

```csharp
using System;
using OpenTK;
using OpenTK.Input;
using OpenTK.Graphics;
```

We can add this to get our first OpenGL window!

```csharp
using (var game = new GameWindow(1024, 768,                     //ask for this window size
                                 GraphicsMode.Default,          //opentk picks the default format
                                 "Tutorial 01",                 //title in the window
                                 GameWindowFlags.Default,       //creates a default window style
                                 DisplayDevice.Default,         //tells it to pick the default monitor
                                 3,3,                           //we want opengl 3.3
                                 GraphicsContextFlags.Default   //default context
                                ))
{
    game.Visible = true;   //show the window

}
```

Build this and run. A window should appear, and be closed right away. Of course ! We need to wait until the user hits the Escape key :

```csharp
//variable to store the latest keyboard state
KeyboardState keyboard;
do
{
    // Draw nothing, see you in tutorial 2 !

    // Swap buffers
    game.SwapBuffers();
    game.ProcessEvents();

    //we need to poll the current keyboard state
    keyboard = OpenTK.Input.Keyboard.GetState();
}   // Check if the ESC key was pressed or the window was closed
while (!keyboard[Key.Escape]);
```

And this concludes our first tutorial ! In Tutorial 2, you will learn how to actually draw a triangle.

Here is the final output...

```csharp
using System;
using OpenTK;
using OpenTK.Input;
using OpenTK.Graphics;

namespace T1___Opening_a_window
{
    class Program
    {
        static void Main(string[] args)
        {
            using (var game = new GameWindow(1024, 768,                     //ask for this window size
                                             GraphicsMode.Default,          //opentk picks the default format
                                             "Tutorial 01",                 //title in the window
                                             GameWindowFlags.Default,       //creates a default window style
                                             DisplayDevice.Default,         //tells it to pick the default monitor
                                             3, 3,                          //we want opengl 3.3
                                             GraphicsContextFlags.Default   //default context
                                            ))
            {
                game.Visible = true;   //show the window

                //variable to store the latest keyboard state
                KeyboardState keyboard;
                do
                {
                    // Draw nothing, see you in tutorial 2 !

                    // Swap buffers
                    game.SwapBuffers();
                    game.ProcessEvents();

                    //we need to poll the current keyboard state
                    keyboard = OpenTK.Input.Keyboard.GetState();
                }   // Check if the ESC key was pressed or the window was closed
                    // Also make sure they didn't click the "X" to close the window
                while (!game.IsExiting && !keyboard[Key.Escape]);
            }
        }
    }
}
```