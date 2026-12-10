# Meta Quest Set Up Guide

## Import HISPlayer SDK
Extract the SDK from the .zip file, copy the `HISPlayer` folder and paste into the `Plugins/` directory in your project’s root (If that directory doesn’t exist, create one).

<p align="center">
  <img width="371" height="219" alt="image" src="https://github.com/user-attachments/assets/a06c3074-3aef-443e-8536-2becdccd1e97" />
</p>

Then, go into the `HISPlayer` directory and open the `HISPlayer.uplugin` file. You need to check that the **Engine Version** in this file matches the Unreal Engine version of your project.

> ⚠ Don’t worry about the full version number. The **Engine Version** field only cares about the **major** and **minor** version numbers. Ignore the patch number.

Example:
1. Suppose your project uses **Unreal Engine 5.5.4**.  
2. Open `HISPlayer.uplugin`.  
3. Locate the field `"Engine Version"`.  
4. Enter only the **major** and **minor** numbers: `5.5.0`.  
   - ✅ Correct: `5.5.0`  
   - ❌ Incorrect: `5.5.4` (the patch number `.4` will be ignored anyway)  

This ensures that HISPlayer is recognized as compatible with your Unreal Engine project.  

If you are unsure, always use `X.Y.0` where `X` is the major version and `Y` is the minor version of your Unreal Engine.

<p align="center">
<img width="300" height="39" alt="image" src="https://github.com/user-attachments/assets/99731622-62ef-423c-8875-9aff98f5de60" />
</p>

Open your project and go into **Edit > Plugins**, look for the `HISPlayer` plugin and if it’s disabled, enable it and restart the project.

<p align="center">
<img width="933" height="121" alt="image" src="https://github.com/user-attachments/assets/ac60e0a0-0625-45ed-9ae0-067ef31b63d3" />
</p>

## Set Default Build Settings Version
It is preferable to use the HISPlayer SDK in a C++ project, rather than in an only blueprint one. To create a C++ project from an only blueprint project, go to **Tools > New C++ Class** and follow the indications to create a new one. Any kind of C++ parent class will work.

<p align="center">
<img src="./images/CreateScript.png">
</p>

Make sure that the `YourProjectName.Target.cs` and `YourProjectNameEditor.Target.cs` scripts located in the `Source` directory have the following setup:

```
public class HISPlayerVRSampleTarget : TargetRules
{
	public HISPlayerVRSampleTarget(TargetInfo Target) : base(Target)
	{
		Type = TargetType.Game;
#if UE_5_8_OR_LATER
		DefaultBuildSettings = BuildSettingsVersion.V7;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_8;
#elif UE_5_7_OR_LATER
		DefaultBuildSettings = BuildSettingsVersion.V6;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_7;
#elif UE_5_4_OR_LATER
		DefaultBuildSettings = BuildSettingsVersion.V5;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_4;
#else
        DefaultBuildSettings = BuildSettingsVersion.V2;
#endif
		ExtraModuleNames.Add("HISPlayerVRSample");
    }
}
```

```
public class HISPlayerVRSampleEditorTarget : TargetRules
{
	public HISPlayerVRSampleEditorTarget(TargetInfo Target) : base(Target)
	{
		Type = TargetType.Editor;
#if UE_5_8_OR_LATER
		DefaultBuildSettings = BuildSettingsVersion.V7;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_8;
#elif UE_5_7_OR_LATER
		DefaultBuildSettings = BuildSettingsVersion.V6;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_7;
#elif UE_5_4_OR_LATER
		DefaultBuildSettings = BuildSettingsVersion.V5;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_4;
#else
        DefaultBuildSettings = BuildSettingsVersion.V2;
#endif
		ExtraModuleNames.Add("HISPlayerVRSample");
    }
}
```

The `HISPlayerVRSample` is a C++ project which already include this lines of code so, in case you are using it, you can skip to the next section.

## OpenXR Plugins

You need to enable the OpenXR plugins. Go to **Edit > Plugins**, search for and enable the following:

- `OpenXR`
- `OpenXREyeTracker`
- `OpenXRHandTracking`

<p align="center">
  <img 
    alt="image" 
    src="https://github.com/user-attachments/assets/0d578793-dcb2-4bbd-915c-83d800a993ee"
    style="max-width: 100%; height: auto;"
  />
</p>

The `HISPlayerVRSample` is a C++ project which already includes this lines of code so, in case you are using it, you can skip to the next section.

## Import BP_HISPlayer
To use HISPlayer’s functionalities in your Level, you need to add the `BP_HISPlayer`. It is located inside `Content Browser > HISPlayer Content > Blueprint`.

<p align="center">
<img width="477" height="313" alt="image" src="https://github.com/user-attachments/assets/be595bc6-ccd8-45c0-94c4-0735825edca9" />
</p>

If you can’t find the `HISPlayer Content` directory in the Content Browser, check **“Show Plugin Content”** in **View Options**.

<p align="center">
<img src="./images/show-content.png">
</p>

Add the `BP_HISPlayer`.

<p align="center">
  <img 
    alt="image" 
    src="https://github.com/user-attachments/assets/bcd0377d-395e-4280-a6d9-235cd17045e6"
    style="width: 100%; height: auto; max-width: 2531px; aspect-ratio: 2531 / 1096;"
  />
</p>

To render the content, you need to set an actor with `M_HISPlayerMat` as Material.

<p align="center">
  <img 
    alt="image" 
    src="https://github.com/user-attachments/assets/471a0e80-5c9d-4be0-87f0-2edd941ceaa7"
    style="width: 100%; height: auto; max-width: 2528px; aspect-ratio: 2528 / 1115;"
  />
</p>

## Configure HISPlayer multistream properties
Set the player’s parameters as desired in your `BP_HISPlayer` actor for single stream and multistream.
It is possible to add more than one stream using one instance of the `BP_HISPlayer`, by adding more elements to the **Stream URL** and **Target Actors** arrays.

<p align="center">
<img src="./images/playback-props.png">
</p>

You can modify the behavior of the `BP_HISPlayer` as desired or use a custom blueprint, as long as it follows the original structure.

<p align="center">
<img src="./images/graphic.png">
</p>

Use the **HISPlayer API** to add your own implementation.

## License Key

Input the license key that is associated with the SDK. If the license key is not valid, the player won’t work and will throw an error message.

To find this field, go to the Level Outliner and look for the `BP_HISPlayer` actor. Then, in the **Details** window, locate the **HISPlayer** section.

<p align="center">
<img width="849" height="681" alt="image" src="https://github.com/user-attachments/assets/74e9097f-4ab4-41f9-adf0-570e11995b91" />
</p>

## HISPlayer XR Video Layer
To play Widevine L1 DRM content and high resolution video, please refer to [XR Video Layer](./xr-video-layer.md).

## Configure Android Project Settings
Please go to **Edit > Project Settings > Platforms > Android**.

Make sure that you have clicked **Configure Android Settings**.
<p align="center">
<img src="https://github.com/HISPlayer/UnrealAndroid-SDK/assets/32887298/a804c07a-1a17-4fe0-8ef5-c3ed0c006930">
</p>

## HISPlayer VR Sample
### Download the Sample
Please, download the sample here: [**HISPlayer VR Sample**](https://downloads.hisplayer.com/Unreal/Quest/HISPlayerVRSample_v2.2.0.zip) (no need to download it if you have received it in the email).

### Import HISPlayer SDK
Please use HISPlayer SDK v3.1.0-xr and above with **Vulkan** support.

If you have not imported HISPlayer SDK yet, please follow the [Setup Guide](./setup-guide.md).
Extract the SDK from the .zip file, copy the `HISPlayer` folder and paste into the `HISPlayerVRSample\Plugins` directory.

### Using the Sample
The HISPlayer VR Sample default UE version is 5.5. If you want to update it to a higher UE version, please do the following:
- Right click on the `HISPlayerVRSample.uproject` file, select the option **"Switch Unreal Engine Version"** and select your UE version.

Open `HISPlayerVRSample.uproject`.

### Available Levels
Once the project is opened, you should be inside the `MainMenuLevel` map. You can select other levels from `Content Browser > HISPlayerResources > Levels` and please input your **license key** for each level:
- `MainMenuLevel`. Input **license key** in `BP_Menu`.
- `HISPlayerVR180StereoscopicLevel`. Input **license key** in `BP_HISPlayer`.
- `HISPlayerVR360Level`. Input **license key** in `BP_HISPlayer`.
- `HISPlayerVRLevel`. Input **license key** in `BP_HISPlayer`.
- `HISPlayerVRLevelMultistream`. Input **license key** in `BP_HISPlayer`.
- `HISPlayerVRStereoscopicLevel`. Input **license key** in `BP_HISPlayer`.
- `HISPlayerVRAmbisonicLevel`. Input **license key** in `BP_HISPlayer`.
- `HISPlayerVRDRML1Level`. Input **license key** in `BP_HISPlayer`.

<p align="center">
  <img 
    alt="image" 
    src="https://github.com/user-attachments/assets/4220a39b-71ac-4c67-b900-5d452ebc5988"
    style="max-width: 100%; height: auto;"
  />
</p>

`MainMenuLevel` is a scene for downloading content and playing it offline. When a media item is selected, the project moves to the `HISPlayerVRLevel`, `HISPlayerVR180StereoscopicLevel` or `HISPlayerVR360Level` scene and plays the content. The target scene is determined by `Screen Type`.

If the selected content has already been downloaded, it is played in offline mode.

The test content list is defined at `Content Browser > HISPlayerResources > Contents > TestContents`.

<p align="center">
  <img width="670" alt="image" src="images/testContents.png" />
</p>

You can modify the content list by editing its entries.

<p align="center">
  <img width="900" alt="image" src="images/testContentsDetail.png" />
</p>

For scenes `HISPlayerVR360Level` and `HISPlayerVR180StereoscopicLevel`, the meshes `SM_HISPlayer_Sphere` and `SM_HISPlayer_180Sphere` are used as actors to render the videos. These actors are attached to `BP_HISPlayer`.

<p align="center">
  <img width="500" alt="image" src="https://github.com/user-attachments/assets/274a5a0e-11c6-4bad-9b25-8d8b9ca5618d" />
</p>

### Sample Description
The HISPlayer VR Sample is made based on the Unreal Engine [Virtual Reality Template](https://dev.epicgames.com/documentation/en-us/unreal-engine/vr-template-in-unreal-engine?application_version=5.3)


The important UI components are located in `HISPlayerVRSample\Content\HISPlayerResources\UI`:
- `HISPlayer_UI.uasset`: Widget Blueprint of the video playback control UI
- `HISPlayer_UI_Actor.uasset`: Blueprint class to place the `HISPlayer_UI` widget to VR space. The `HISPlayer_UI` is attached as a widget component.
- `HISPlayer_UI_OnClick.uasset`: Represents an abstract game action for `HISPlayer_UI` that can be mapped to Meta Quest left and right hand controllers 

<p align="center">
  <img alt="image" src="https://github.com/HISPlayer/UnrealAndroid-SDK/assets/32887298/f8ea1676-89c7-4bf0-a6f7-e1c57291c764">
</p>

The HISPlayer UI components are connected to the default VRTemplate's device input action mapping (`IMC_Default`) and Blueprint class (`VRPawn`):
- `HISPlayerVRSample\Content\VRTemplate\Input\IMC_Default.uasset`: The `HISPlayer_UI_OnClick` is mapped in this input mapping context asset. It represents the Meta Quest left and right hand controllers input action for `HISPlayer_UI`.
<p align="center">
  <img alt="image" src="https://github.com/HISPlayer/UnrealAndroid-SDK/assets/32887298/62b5a0d8-720d-4cba-8de5-790a715a88ed">
</p>

- `HISPlayerVRSample\Content\VRTemplate\Blueprints\VRPawn.uasset`: a Pawn is the physical representation of the user and defines how the user interacts with the virtual world. In the VR Template, the Pawn contains the logic for input events from the motion controllers. You can also control the behavior of Meta Quest left and right hand controller through `WidgetInteractionLeft` and `WidgetInteractionRight`. The Blueprint also controls the UI interaction with the Meta Quest left and right hand controllers emulating the left-mouse click. 
<p align="center">
  <img alt="image" src="https://github.com/HISPlayer/UnrealAndroid-SDK/assets/32887298/77e24f0b-32b8-4ea9-a22c-6c98b2582ece">
</p>
