Configurations for the Mod can be modified either in the in-game panel or in the option menu.
> under construction

### Camera Rotation Sensitivity
### Camera Field of View
### Smooth Transition
### Key Mappings

## [[Free-Camera|Camera Mode#Free-Camera Mode]] mode options
### Ground Clipping Option
- None:
- SnapToGround:
- PreventClip [default]:

## [[Walk-Through|Camera Mode#Walk-Through Mode]] mode options
### Manual Target Switch

### Technical

## Configuration File

There is another way to modify configurations other than in-game GUI.

Under the Steam Library Folder (usually `.../Steam/steamapps/common/Cities_Skylines/`) resides the configuration file `FPSCameraConfig.xml`. The file is only loaded when the mod is enabled, the game starts, or the `Reload Configurations` button in Option Menu is clicked. Therefore, either modify the file before the game starts, or click the button right after any modification (*any change of configurations by GUI will overwrite the configuration file).

![InfoPanel](https://raw.githubusercontent.com/wiki/Asu4ni/CitiesSkylines-FPSCamera/images/ReloadConfig.png)

Other than the normal configuration file, there is another file `FPSCameraOffset.xml` storing default camera settings. Each entry represents the setting for a kind of vehicle or human. The 5 numbers separated by commas from each entry's value are:

- forward direction of camera position offset
- up direction of camera position offset
- right direction of camera position offset
- horizontal direction of camera angle offset (positive to the right)
- verticle direction of camera position offset (positive to the top)
