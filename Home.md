Welcome to the PANG wiki!

**PANG Github Project** is the result of some software I wrote and use in videogame development training courses. The main objective of those courses is to teach game development from scratch, focusing on some modern patterns and best practice like API abstraction and OOP, while having fun developing a classic arcade game in modern C# programming language.

**Important note:** All original PANG arcade game assets are property of their respective owners (probably the Mitchell Corporation and Capcom). They are currently available at www.spriters-resource.com and have been included in this project for educational purposes only. 

The software has been structured in 2 layers:

* PangCore: holds the the game-related logic, which is (and should be) totally API-independent
* Pang_XX_2015: which are the output projects in Visual Studio 2015 flavor. This ones implement all the API-dependent stuff, and there's one for each platform supported (currently one for Windows-GDI and another one for Windows-SharpDX). 

Implementing new flavors of PANG for other platforms should be as easy as implementing the Renderer and Input layers.

I´ll add more documentation here as soon as I can. 

Cheers, 

