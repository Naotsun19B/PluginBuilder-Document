![UE Version](https://img.shields.io/badge/Unreal%20Engine-4.27--5.9-0e1128?logo=unrealengine&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![License: Fab Standard License (Fab EULA)](https://img.shields.io/badge/License-Fab%20Standard%20License%20%28Fab%20EULA%29-blue)](https://www.fab.com/eula)
[![X (formerly Twitter) Follow](https://img.shields.io/twitter/follow/Naotsun_UE?style=social)](https://twitter.com/Naotsun_UE)

# PluginBuilder

![Plugin](https://user-images.githubusercontent.com/51815450/236666641-574dcfbd-9588-4192-87f1-33e13d713e55.png)

<!--ts-->
* [Description](#Description)
* [Requirement](#Requirement)
* [Installation](#Installation)
* [Features And Usages](#features-and-usages)
* [Settings](#Settings)
* [If the installed engine is not displayed](#if-the-installed-engine-is-not-displayed)
* [License](#License)
* [Author](#Author)
* [Development Cooperation](#development-cooperation)
* [History](#History)
<!--te-->

## Description

Adds a tools menu to build plugin with multiple engine versions and compress the built plugin into a zip file that can be submitted to the marketplace.

## Requirement

Target version : UE4.27 ～ 5.9    
Target platform : Windows  

## Installation

Put the [Plugins/PluginBuilder](https://github.com/Naotsun19B/PluginBuilder) folder in your project's Plugins folder.  
Or install from the [marketplace](https://www.unrealengine.com/marketplace/en-US/product/pluginbuilder).  
If the feature is not available after installing the plugin, it is possible that the plugin has not been enabled, so please check if the plugin is enabled from Edit > Plugins.

## Features And Usages

You can access the functionality of this plugin from Package Plugin in the editor's Build menu (File menu in UE4).  

![BuildPlugin](https://user-images.githubusercontent.com/51815450/236683732-c4e03f0f-4534-4d1e-85bb-be34829dbf7d.png)
![EngineVersions](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/637b6282-d4ee-41a1-a142-511a4abfb8eb)
![TargetPlatforms](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/5f4f654d-b5a9-45cc-bf3e-42564fa0dcf4)
![BuildTargets](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/1052c6f7-54ae-4cbf-8370-18009459e7e0)

| **Item**                    | **Item**                                | **Description**                                                                                                                                                                                                                                                                                |
|-----------------------------|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Run All Steps               |                                         | Runs all configured steps (build, zip, upload) based on the current build configuration.                                                                                                                                                                                                       |
| Individual Steps            | Build Plugin Only                       | Runs only the build step without creating a zip file or uploading to cloud storage.                                                                                                                                                                                                            |
|                             | Zip Plugin Only                         | Creates a zip file from the existing build output without rebuilding or uploading.                                                                                                                                                                                                             |
|                             | Upload to Cloud                         | Uploads existing zip files from the PackagedPlugins folder to cloud storage.                                                                                                                                                                                                                   |
| Build Configuration         | Engine Versions                         | Specifies the engine versions to build the plugin.                                                                                                                                                                                                                                             |
|                             | No Host Platform                        | Whether to prevent editor platform compilation on the host.                                                                                                                                                                                                                                    |
|                             | Host Platforms                          | Specifies the host platforms to build the plugin.                                                                                                                                                                                                                                              |
|                             | Target Platforms                        | Specifies the target platforms to build the plugin.                                                                                                                                                                                                                                            |
|                             | Rocket                                  | Whether to handle older versions that do not use the Rocket.txt file.                                                                                                                                                                                                                          |
|                             | Create Sub Folder                       | Whether to create a subfolder in the output built plugins folder.                                                                                                                                                                                                                              |
|                             | Strict Includes                         | Whether to judge the header inclusion of the plugin code strictly.                                                                                                                                                                                                                             |
|                             | Unversioned                             | Whether to embed the engine version to be built into the uplugin file.                                                                                                                                                                                                                         |
| Build Target                |                                         | Select the plugin to build.                                                                                                                                                                                                                                                                    |
| Zip Up Configuration        | Zip Up                                  | Whether to create a zip file that contains only the files we need after the build.                                                                                                                                                                                                             |
|                             | Output All Zip Files To Single Folder   | Whether to put the zip files into a single folder.<br/>If false will use a per engine folder for each zip file.                                                                                                                                                                                |
|                             | Keep Binaries Folder                    | Whether the zip folder should keep the binaries folder.<br/>Marketplace submissions expect the binaries folder to be deleted.                                                                                                                                                                  |
|                             | Keep .uplugin Properties                | Whether to keep the properties of uplugin that are deleted when outputting from UAT even after outputting.<br/>Examples of properties to delete by UAT: IsBetaVersion, IsExperimentalVersion, EnabledByDefault, etc.<br/>Marketplace submissions expect to use the uplugin file output by UAT. |
|                             | Append Engine Version To Zip File Name  | Whether to append the engine version to the zip file name (e.g. `PluginName1.0-UE5.9.zip` instead of `PluginName1.0.zip`).                                                                                                                                                                    |
|                             | Compression Level                       | The compression strength when compressing the built plugin into a zip file.                                                                                                                                                                                                                    |
| Cloud Storage Configuration | Auto Upload Zip Files                   | Whether to automatically upload packaged zip files to cloud storage after the zip step completes.                                                                                                                                                                                              |
|                             | Get Share URLs                          | Whether to retrieve a shareable URL for each uploaded file.                                                                                                                                                                                                                                    |
|                             | Conflict Behavior                       | Determines what happens when a file with the same name already exists on cloud storage (`Replace` / `Rename` / `Fail` / `Ignore`).                                                                                                                                                             |
| Build Settings...           |                                         | Opens the settings for Plugin Builder.                                                                                                                                                                                                                                                         |
| Cloud Storage Settings...   |                                         | Opens the cloud storage provider settings (e.g. OneDrive).                                                                                                                                                                                                                                     |

![Packaging](https://user-images.githubusercontent.com/51815450/236683791-a3c05c65-f1de-4ef4-9a60-1652782e0d12.png)

During packaging, build progress is printed to the output log.  
On the editor notification, you can also cancel the package processing or open the output log.  

## Settings

![KeyboardShotcuts](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/df529a90-11ed-4059-8830-1cd33231c458)

The shortcut keys corresponding to the menus introduced in "Functions and Usage" can be changed from Keyboard Shortcuts in Editor Preferences.  

![Settings](https://github.com/Naotsun19B/PluginBuilder-Document/assets/51815450/87b934f8-b944-4b9f-a1aa-6f306ecbf3fa)

| **Category** | **Item**                                                    | **Description**                                                                                                                                                              |
|--------------|-------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Build Target | Search Only Enabled                                         | Whether to ensure that only valid plugins appear in the list of build targets.                                                                                               |
|              | Contains Project Plugins                                    | Whether to make plugin  in the project's plugins folder appear in the list of build targets.                                                                                 |
|              | Contains Engine Plugins                                     | Whether to make plugins in the engine's plugins folder appear in the list of build targets.                                                                                  |
| Output       | Select Output Directory Manually                            | Whether to select the output directory before starting the packaging process.                                                                                                |
|              | Output To Build Directory Of Each Project                   | Whether to use the Build directory for each project as the output directory.                                                                                                 |
|              | Output Directory Path                                       | A path to the directory where the packaged plugin will be output.                                                                                                            |
| Misc         | Use Friendly Name                                           | Whether to use friendly names in plugin output files, editor menus, etc.                                                                                                     |
|              | Show Only Logs From This Plugin When Package Process Starts | Whether to change the output log filter to show only log categories for this plugin when starting the package process.<br/>This feature is only available in UE5.1 or later. |
|              | Stop Packaging Process Immediately                          | Whether to stop the packaging process as soon as the cancel button is pressed during packaging.<br/> !!CAUTION!! You may get an error from UBT as it kills the process.      |
| Cloud Storage | Cloud Storage Provider                                     | The cloud storage provider to use when uploading packaged plugins (`OneDrive`).                                                                                              |

### OneDrive Settings

| **Category**   | **Item**               | **Description**                                                                                                      |
|----------------|------------------------|----------------------------------------------------------------------------------------------------------------------|
| Authentication | Client ID              | The Client ID of the Azure AD app used for OneDrive authentication.                                                  |
|                | Authentication Actions | Sign In / Sign Out buttons for OneDrive OAuth2 authentication.                                                       |
|                | User Display Name      | The display name of the signed-in Microsoft account (read-only).                                                     |
| Upload         | Base Folder Path       | The base folder path inside OneDrive where plugins will be uploaded. Leave empty to upload directly under My files.  |

## If the installed engine is not displayed

This occurs when engine information is not registered in the Windows registry for any reason when installing the engine.  
Reinstalling the engine will fix this problem, but you can also fix it by using the steps below.

1. Open Registry Editor (Search for "regedit" in the Windows taskbar search box)
2. Open the folder with the path below
   Computer\HKEY_LOCAL_MACHINE\SOFTWARE\EpicGames\Unreal Engine\
3. Copy the folder of another installed version and change the folder name to the engine version you want to register.
4. Change the InstalledDirectory property in the renamed folder to the path where the engine you want to register is installed.

## License

Source code is available on GitHub under the [MIT License](https://en.wikipedia.org/wiki/MIT_License).  
The package distributed on Fab is provided under the [Fab Standard License (Fab EULA)](https://www.fab.com/eula).  
Unless explicitly stated otherwise, all documentation content in this repository is © 2022-2027 Naotsun. All rights reserved.

## Author

[Naotsun](https://twitter.com/Naotsun_UE)

## Development Cooperation

[@RyanDowlingSoka](https://twitter.com/RyanDowlingSoka)
[themorfeus](https://github.com/themorfeus)

## History

- (2026/12/14) v2.0  
  Added support for UE5.9  
  Added OneDrive cloud storage integration (automatic ZIP upload, share URL retrieval, conflict behavior options)  
  Added Individual Steps submenu (Build Plugin Only / Zip Plugin Only / Upload to Cloud) and renamed Build Plugin to Run All Steps  
  Improved packaging progress notifications with per-type task counters and current task progress percentage  
  Fixed a crash when closing the editor after packaging

- (2026/06/18) v1.9  
  Added support for UE5.8  
  Added copying of Config folder during zipping up of the plugin  
  Added a feature to append the engine version to the output ZIP file  
  Improved editor notifications during builds

- (2025/11/13) v1.8  
  Added support for UE5.7  
  Fixed a bug where build configurations were not loaded correctly  
  Improved so that platforms that are not installed cannot be selected    
  Fixed a crash that occurred on startup

- (2025/06/04) v1.7  
  Added support for UE5.6  
  Fixed a bug where settings such as editor preferences and build configurations were not saved correctly  
  Build configuration settings have been changed to be saved for each project  
  Added Clear presets to deselect all engine versions

- (2024/12/24) v1.6  
  Added support for UE5.5  
  Fixed formatting error in TargetPlatform argument  

- (2024/04/24) v1.5  
  Added support for UE5.4  
  In UE5.3, using "Strict Includes" will cause a build error in the engine code, so we have taken measures to prevent it from being used automatically only in UE5.3  
  Added three settings items: "No Host Platform", "Host Platforms", and "Unversioned"

- (2023/09/07) v1.4  
  Added support for UE5.3

- (2023/06/26) v1.3  
  Added All to engine version preset button  
  Changed to remember the value for each project only for build targets  
  Changed to use UAT's Zip Utils for zip file compression  

- (2023/05/09) v1.2  
  Added option to use plugin Friendly Name for editor tool menu, output directory name, etc.  
  Added option to include Binaries in zip file  
  Added option to output all zip files to one directory  
  Added option to copy .uplugin file properties to exported plugins  
  Added an option to the editor preferences to show only this plugin's log in the output log when package processing is started (Only available in UE5.1 or later)  
  Added preset button to tool menu to select engine version  
  Added support for UE5.2  

- (2023/05/09) v1.1  
  Fixed a bug that the successful editor notification was displayed even if there were errors  

- (2023/05/07) v1.0   
  Publish plugin
