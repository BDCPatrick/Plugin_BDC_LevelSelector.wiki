Welcome to the installation manual for the BDC_LevelSelector Plugin.
***

![](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/Thumb.png?raw=true)    ![](https://github.com/BDCPatrick/BDC_LevelSelector/blob/main/Resources/Level_Selector_Preview.png?raw=true)
***
This one is pretty simple.

## Option - A
Clone this Repository (`main` branch is stable) into your Project's Plugin Folder
`Projectname/Plugins/<here>`
using PowerShell in the Plugins Directory with:
`git clone https://github.com/BDCPatrick/BDC_LevelSelector.git`

After that, right lick your UProject File and "Generate Visual project Files".

Open your Solution with the IDE of your choice and compile.

## Option - B
Download the Repository (`main` branch is stable) as ZIP file and extract it to your Project's Plugin Folder
`Projectname/Plugins/<here>`

After that, right lick your UProject File and "Generate Visual project Files".

Open your Solution with the IDE of your choice and compile.

## Where is it?
You will find the level Selector after starting the Editor, in the Main Toolbar (where the Play Button is located, too)

The Selector reads your Content Browser recursively.
So it should find all your Levels in your Content Folder and all Subfolders of it, automatically.

## Special Features
* With the little Star Icon, you can mark a Level as Favorite. Favorite Levels are always placed at the Top of the List.
* The Search Button opens the Content browser at the Level-Asset location.
* The Tag Box allows you to select a GameplayTag to be shown beside the Level, for whatever reason you want to add one ;)
* The C-Button is to update the List manually, if something of the automatic lookup went wrong.