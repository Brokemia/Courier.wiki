Custom levels for The Messenger are created in the Unity Editor, built into AssetBundles, and included in a mod for Courier to load.


1. Download [Unity Hub](https://unity3d.com/get-unity/download) and install Unity 2017.4

2. Download the [custom level template](https://drive.google.com/uc?export=download&id=1BcsEKSDjZnLuemx45CMavO8MqXYmoRPO)

3. Extract the zip you just downloaded

THE FOLLOWING INSTRUCTIONS ARE CURRENTLY BEING UPDATED

4. Click on Assets -> Import Package -> Custom Package...

![](https://i.imgur.com/R346bI3.png)

5. In the file selection box, choose the Template.unitypackage you downloaded in step 2 and click "Import" in the box that appears

![](https://i.imgur.com/k6CmIXr.png)

6. Download this [TagManager.asset](https://cdn.discordapp.com/attachments/708098259624657077/714231356833529866/TagManager.asset) and replace the TagManager.asset in the ProjectSettings folder in your Unity project

7. Edit the scene saved in Assets/Scene/3-Scene/Modded or use it as an example to make your own scene.

    a. Many aspects of levels, such as tiles and entities, are handled through [Rotorz Tile Systems](https://github.com/rotorz/unity3d-tile-system/). The template contains 5 tile systems. 

    * Middleground_8 is for 8-bit foreground tiles
    * Background_8 is for 8-bit background tiles
    * GPI_8 is for things like pits, enemies, and lanterns that have some interactivity, but are specifically in 8-bit
    * GPI_8_and_16 has a similar purpose to GPI_8, but is for things that are in both 8 and 16 bit
    * Camera contains all the screen edges that define rooms
    To access the tile systems, first open the Rotorz Tile Systems tool window by clicking on Window -> Rotorz Tile System
    
    ![](https://i.imgur.com/cskJK5C.png)

    Once you have that window, you can access the other windows for working with tile systems by clicking the menu icon -> Editor Windows -> whichever window you want to open. For more information on working with Rotorz Tile Systems, check out [the wiki](https://github.com/rotorz/unity3d-tile-system/wiki)
8. When you're finished editing your level, go to the Rotorz Tile Systems Tools window and click the menu icon -> Build Scene...

![](https://i.imgur.com/9ORS9hs.png)

When it asks you what you want to save the built scene as, make sure the name you choose is not the same as the template scene and that it ends in `_Build`, NOT `_build`

9. Go to Window -> AssetBundle Browser

![](https://i.imgur.com/ZOERY3Q.png)

10. Right click in the window that appears, choose Add new bundle, and name your bundle

![](https://i.imgur.com/oydx0Gi.png)

11. Drag your scene asset into the box on the right side of the window, go to the Build tab in that window, and click the build button

12. Your AssetBundle will be saved to the YourProjectDirectory\AssetBundles\StandaloneWindows folder. Go to that folder and get the AssetBundle and .manifest file for your level. These two files will go in the AssetBundles folder in your mod

13. Load up The Messenger with Courier installed, choose Play Mod Levels from the title screen, and try out your level in-game