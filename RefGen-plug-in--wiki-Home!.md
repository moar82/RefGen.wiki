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

If the above requirements are met, the plug-in can be installed.

1. You can clone this repo on your computer.
2. Open Eclipse and import it as an existing project into the Workspace
3. Check if the project compiles (check the Problems tab) and if so, export it as a plug-in Development -> Deployable 
   plug-ins and fragments.
4. A wizard will open. Click next, select RefGen in available Plug-ins and fragments.
5. In the destination tab, select install into host.Repository, and then click finish. This will export and install the 
   plug-in in Eclipse.

# Tutorial
You can watch our tutorial online in the [following web address](https://youtu.be/WaHfEK6DUag).

# Simulation Mode
RefGen can be executed in simulation mode.  Simulation mode build an abstract code design model, detect anti-patterns, generate a sequence of refactoring candidates and apply them to the code design model, not to the code.  This option is useful for researchers, or practitioners that do not want to affect their code, but are curious to analyze the solutions proposed by RefGen.  Moreover, you can compute QMOOD model quality functions on the original and the refactored code design model.  
Please check the page [Simulation Mode](https://github.com/moar82/RefGen/wiki/Simulation-Mode-of-RefGen) in this wiki.