Hello! Thank you for having interest in this project.
Before we start i would like to say that you should NEVER do git pull if you are making a game. it will overwrite EVERYTHING you modified.
That is because you are basically modifying the engine itself. also the wiki is linux only and no wiki for windows exists currently. 

Anyway onto the basics.

## 1. CLONE
ofcorse the first thing you need is the engine

clone the engine by http:    https://github.com/filik19/klocked-engine.git (or download it [here](https://github.com/filik19/klocked-engine/releases/latest))

into a folder that you want.

## 2. REQUIREMENTS
the only requirements are programs and extensions that you need ()

* VSCODE: https://code.visualstudio.com/
* VSCODE C++ debugger: https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools
* gcc & g++: sudo pacman gcc g++ , or any other package managers (you can use the tutorial from the desc of the c++ debugger for win)

now open the repo in vscode.
congrats!

## 3. CHANGING THE NAME OF EXECUTABLE (optional)
follow these steps:
1. nano buildproject
2. look for "build/klocked" on the last line then rename it "build/yourgame" and also the last line
3. CTRL+O, ENTER, CTRL+X
