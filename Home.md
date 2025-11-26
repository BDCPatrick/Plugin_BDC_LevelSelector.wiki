Welcome to the little Doc for the BDC_LevelSelector Plugin.
***

![](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/Thumb.png?raw=true)    ![](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/Level_Selector_Preview.png?raw=true)
***
this is just a small Plugin, adding a Combobox to the Toolbar of the Unreal Editor.
This Combobox gets automatically (and recursively) filled with all Level Assets of your Content Folder.

Selecting a Level there, changes the Editor Level, too.
So no crawling through your Content Folders, to find the Level of desire.

# How to Install?
## Option - A
Clone this Repository (`main` branch is stable) into your Project's Plugin Folder
`Projectname/Plugins/<here>`
using PowerShell in the Plugins Directory with:
`git clone https://github.com/BDCPatrick/BDC_LevelSelector.git`

After that, right-click your UProject File and "Generate Visual project Files".

Open your Solution with the IDE of your choice and compile.

## Option - B
Download the Repository (`main` branch is stable) as ZIP file and extract it to your Project's Plugin Folder
`Projectname/Plugins/<here>`

After that, right-click your UProject File and "Generate Visual project Files".

Open your Solution with the IDE of your choice and compile.

## No C++
You can download the Binary build from the [Releases page](https://github.com/BDCPatrick/BDC_LevelSelector/releases) and extract it into your Project's Plugins Folder.<br>After that, you can find the Plugin in the Plugins manager of your project, to enable it.

## FAB
You can support my Work by buying the Plugin from [Fab.com](https://www.fab.com/listings/1ee8fe29-4f1f-41fe-8cd2-5176a62f2e1c).
You then can download the Plugin through your Fab library.
The Library Version is the same as the latest of the [Releases page](https://github.com/BDCPatrick/BDC_LevelSelector/releases).

## Where is it?
You will find the level Selector after starting the Editor, in the Main Toolbar (where the Play Button is located, too)

The Selector reads your Content Browser recursively.
So it should find all your Levels in your Content Folder and all Subfolders of it, automatically.

## Camera favorites
![Image_CameraFavorites](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/LevelSelector_CameraFav_1.png?raw=true)<br>
![Image_CameraFavorites](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/LevelSelector_CameraFav_2.png?raw=true)![Image_CameraFavorites](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/LevelSelector_CameraFav_3.png?raw=true)<br>
The Camera favorites is new in version `1.1`.<br>
It adds an overlay to the Top-right corner of the Level Editor Viewport.<br>Here, you can enter a Name of the favorite, and hit the "+"-Button to add the current Camera View of the Viewport (Location and Rotation) to the List.<br>
At the right of the "+"-Button, you can find the List of all Favorites, stored to the current opened level.<br>
By clicking an Item in this List, the Viewport-Camera jumps to the stored Location and Rotation.<br>
If in the way, you can also collapse/expand the Overlay to get even smaller in the Top-Right corner.

## Special Features
* With the little Star Icon, you can mark a Level as Favorite. Favorite Levels are always placed at the Top of the List.
* The Search Button opens the Content browser at the Level-Asset location.
* The Tag Box allows you to select a GameplayTag to be shown beside the Level. This is to not only support working in teams, but also allows filtering.
* The Refresh-Button on the right of the Selector, is to update the List manually, if something of the automatic lookup went wrong.
* opening the List also contains a Search by name and Filter by tag function to find your Levels easily in the List.

# Recent Changes
### 26.11.2025:
* Added Camera favorites Overlay

### 22.09.2025:
* Updated SaveToProjectDefaultConfig to only update the settings and not override them

### 20.09.2025:
* Added a Searchbar to search for Levels containing a specific string in names.
* Added a Tag Selector to filter Levels by Tag.
* A "X" Button beside Searchbar and Tag resets the filter.
* The Refresh Button-Icon now no longer is stretched.
* Bugfix: Prevented an Editor Crash on shutdown by using stable Icon.

### 17.09.2025:
* Added Favorite Button to make Levels favorite.
* Favorite levels are always drawn at the Top of the List.
* Tag Box added. Use GameplayTags to tag your levels.
* Find Button added. Opens the Level Asset in the Content Browser

### 16.09.2025:
* Initial Push to the Github Repo as official Release.

# Support:
Support on: [level-selector_support (BDC Discord)](https://discord.gg/sQmBKETDAm)