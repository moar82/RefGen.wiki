Welcome to the RefGen wiki!

# Introduction

This document contains an explanation of how to install and use the RefGen plugin.
RefGen is an Eclipse Plug-in that suggests developers a sequence of refactorings to improve the design quality of a software system, by correcting software anti patterns detected in the different classes. Currently ,it corrects detect five types of anti pattern: Blob, Lazy class, Long parameter List, Spaghetti code and Speculative generality.
The refactoring sequence generated follows an order that maximize the design quality improvement, while eliminating the existence of conflict among  the refactorings suggested.  However, you can cherry-pick the refactorings that you are interested to apply.
You can also run RefGen in simulation mode (not touching the code) to estimate the design quality improvement of applying a complete refactoring sequence.

# Installation Guide
Pre requirements

To install RefGen, it is necessary to comply with the following conditions:
* Eclipse development environment. It has been tested on Java Neon and Java Oxygene versions.
* Java Standard Edition 1.8
* The plug-in has been tested in Windows 10

Installation

If the penalty conditions are met, the plug-in can be installed
1. First, the eclipse installation path must be localized. You must access it
2. We can see that there is a dropins file. with Eclipse closed, we can copy the file RefGen.jar
3. After the copy, start Eclipse and check in the toolbar that we have an icon with a magnifying glass. If this appears, 
   we have the plug-in installed.

