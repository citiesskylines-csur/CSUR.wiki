This article gives a tutorial about creating custom CSUR road assets for Cities:Skylines.

## Prerequisites
* You need to have the **Steam** version of Cities:Skylines. Distributions from other platforms do not work with the CSUR code.
* Download and install [Blender](https://www.blender.org/download/), make sure that the version of Blender is **2.8X** (in case Blender 2.9 becomes the default version in the future)
* Add Blender installation path (e.g., C:\Program Files\Blender Foundation\Blender 2.83) to your PATH environment variable. You can follow the guide as in [this link](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/). This step can be confirmed by opening a Powershell window on desktop, type `blender` and hit Enter, Blender will be opened.

## Installation of CSUR software
Download the [CSUR repository](https://github.com/citiesskylines-csur/CSUR) from Github. This repository contains the code to create CSUR road assets and the Cities:Skylines mod for automatic asset import. Download the [RoadElements repository](https://github.com/citiesskylines-csur/RoadElements) from Github. This repository contains the models and textures for CSUR assets. You can either use `git clone` or download each repository as a ZIP file.
> `CSUR` and `RoadElements` should be put into the same folder, as in this screenshot: Otherwise the `csur.ini` configuration file needs to be modified to correctly specify the relative path to `RoadElements`. ![](https://github.com/citiesskylines-csur/CDN/blob/master/Wiki/1.png)

## Create your road asset
The `make.bat` file in the CSUR repository is the entry program to create CSUR assets. Open a Powershell window in the CSUR repository folder, type `./make.bat` followed by the name your road asset, for example, `./make.bat 10DC`. 
> To learn about how CSUR modules are named, see [this video](https://www.youtube.com/watch?v=yKbfjNCxBHM&t=200s) and [this article](https://www.csur.fun/en/docs/guide/core.html#intoduction-to-csur-modules-and-naming).
Other options for road generation are also available.
* Adding an `-r` argument will also create the reverse asset of input, for example, running `./make.bat 4R=4C -r` will create both 4R=4C and 4C=4R.
* Road variants with no bike lane or sidewalks or with only sidewalk can be created by adding `_express` or `_compact` after the name of the asset, respectively. For example, `./make.bat 8DR_compact`. Note that the **the road variants only have the ground mode available**.
* You can also create multiple roads in a single run by listing all the assets for example, `./make.bat 1R6P 1R5P=1R6P 1R6P=2R6P 6R=5R1R6P -r`

After the program successfully runs, a "Blender quit" message will appear on the Powershell window:
![](https://github.com/citiesskylines-csur/CDN/blob/master/Wiki/2.png)


