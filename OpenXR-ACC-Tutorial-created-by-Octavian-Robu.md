# Introduction
With similar specs as mentioned in the parent VR guide, with your config you should be able to run 90hz when not using steamvr. The OpenComposite app reroutes and modifies steamvr api calls to openxr api calls. 
Then, on top of that, you get the OpenXR Toolkit which allows the use of FSR with this mod (not the ingame FSR which for some reason seems to not work properly in VR). 
The result is 80-90 FPS, with 140% scaling in openxr dev tool, 80% fsr and 80-100% ingame resolution scaling (depending on conditions and number of cars to keep 90fps locked). 90fps locked even at race starts, and it looks amazing, No motion reprojection, no SteamVR issues, pure VR JOY

As you go through this guide please follow the below in order. 

# NVIDA Control Panel Settings
First, we are going to be updating some settings in Nvidia - Make sure you have NVIDIA Control Panel then: 
Open > Manage 3D Settings (located on the left, select a task links) > Program Settings > (Select a Program to customize) Assetto Corsa Competizione 

* [NVidia Control Panel](https://drive.google.com/file/d/1Y-2H81s0AyLXroYotdIIZ94davZHeJD4/view?usp=sharing)
* [Nvidia Settings-1](https://drive.google.com/file/d/1ObZ2ttVkWU-cqMcf3-kVYFZhwZX1Ydax/view?usp=sharing)
* [Nvidia Settings-2](https://drive.google.com/file/d/1NzGtiaIsRMgkVoN4s00mjuR5JmE3rhOQ/view?usp=sharing)
* [Nvidia Settings=3](https://drive.google.com/file/d/1_PxBbRVUmFVJlzCw2vJAIuNrDL69eZmH/view?usp=sharing)

## OpenXR OpenComposite
Next, Download the [OpenXR - Campbell Suter](https://gitlab.com/znixian/OpenOVR/-/tree/openxr), navigate down the page to the "Downloading and installation" Section. 

Run OpenComposite.exe. Click 'Switch to OpenComposite', and wait while the DLLs are downloaded. Games will now run via OpenComposite, rather than SteamVR.

To update OpenComposite, run OpenComposite.exe again. The text at the bottom of the window will indicate if an update is available, and if so an update button will appear. Click it and OpenComposite will be updated.

## Install OpenXR Tools for Windows Mixed Reality
Go to the Microsoft store, search "OpenXR Tools for Windows Mixed Reality" and download. Change the following settings,

* [OpenXR Tools Settings](https://discordapp.com/channels/753384256738426951/776513975437230082/981939592901034064)
* [Setup and Desktop Settings](https://cdn.discordapp.com/attachments/776513975437230082/981929078431031326/unknown.png)
* [Headset Display Settings](https://cdn.discordapp.com/attachments/776513975437230082/981929318169071656/unknown.png)

## OpenXR Toolkit
Allows adjustment of FSR, resolution, and monitoring frames (very important do not skip). Download the [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/)

Now boot ACC (in VR), press ctrl+f2 - a purple overlay should display. Set the following settings in the OpenXR overlay (purple menu) 

* 77% resolution 
* 100% Sharpness

Exit the menu and quit ACC

## ACC In-Game Settings File
Add these settings to your video settings. *Documents\Assetto Corsa Competizione\Customs\VideoSettings

* [best_90.json](https://discordapp.com/channels/753384256738426951/776513975437230082/981938382420709386)

## ACC Engine.INI Config File
Then replace your engine.ini file, the easiest way to find this is using the windows search feature or 

*steamapps\common\Assetto Corsa Competizione\AC2\Binaries\Win64

* [Engine.ini](https://cdn.discordapp.com/attachments/776513975437230082/981938838479974400/Engine.ini)

## Menu Bug
Not sure this is needed anymore

 