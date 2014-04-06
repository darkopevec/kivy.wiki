# What are we trying to do?
The first thing I always like to do when using a new framework is load a Tiled .tmx file and display the map in the framework, and get tile-based movement for characters up and running.
* Create a class that loads Kivy-compatible images from Tiled map tile sets
* Create a Kivy Widget that displays a loaded map
* Create a Character widget that can walk around the map with user input

### Prerequisites
Install [PyTMX](https://github.com/bitcraft/PyTMX). The plan is to create a class that loads images that Kivy can use while leveraging the existing PyTMX code.

# Loading Tiled Maps
_TL;DR_: [KivyTiledMap.py](https://gist.github.com/PhoenixWright/10000911)