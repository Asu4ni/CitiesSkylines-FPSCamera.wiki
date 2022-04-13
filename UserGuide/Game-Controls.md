> The following instructions are based on DEFAULT setting.

> All the _key mappings_ are [[configurable|Configurations#Key Mappings]].

## General
Press `` ` `` (`BackQuote`) [_CamToggle_] to switch on/off First Person Camera.
- When FPS Camera is off, [[Free-Camera|Camera Mode#Free-Camera Mode]] mode will be activated.
- When FPS Camera is on in any mode, it will switch off.

##  Camera Controls
### Movement
- Press `W` [_Forward_] / `A`  [_Left_] / `S`  [_Backward_] / `D` [_Right_] keys to move horizontally.
- Press `PgUp`  [_Up_] / `PgDn`  [_Down_] to move vertically.
- Hold down `CapsLock`  [_SpeedUp_] to speed up the movement.

> - In [[Free-Camera|Camera Mode#Free-Camera Mode]] mode, these controls change the position of the camera.
> - In [[Follow|Camera Mode#Follow Mode]] and [[Walk-Through|Camera Mode#Walk-Through Mode]] mode, these controls change the offset of the target view.

- In [[Free-Camera|Camera Mode#Free-Camera Mode]] mode, press `E` [_AutoMoving_] to toggle Auto moving, which moves the camera forward automatically. Hold down `Mouse Secondary` button to pause the movement.

### Rotation
Use **mouse move** to _rotate_ camera direction. (while the **[cursor is hidden](#Cursor-Visibility)**)

### Zooming
Use **scroll wheel** to _zoom_ in/out.
> The action actually changes the _FOV_ (field of view) of the camera.

### Reset
Press `BackSpace`  [_CamReset_] or click **mouse _middle_ button** to reset the camera back to default setting.

Camera default setting:
- Position: set to the initial position with zero offset.
- Angle/Rotation: look horizontally to the front.
- Zooming: set to the initial _[field of view](#Zooming)_ (which is [[configurable|Configurations#Camera Field of View]])
> In [[Free-Camera|Camera Mode#Free-Camera Mode]] mode, it only resets the zooming level.

- In [[Follow|Camera Mode#Follow Mode]] and [[Walk-Through|Camera Mode#Walk-Through Mode]] mode, press `Backslash` (`\`) to save the current camera setting (position offset & angle) as the default.
> Each kind of vehicle or human has its own default camera setting.

## Cursor Visibility
Hold down `Left Ctrl`  [_CursorToggle_] to toggle _cursor_ visibility (show/hide the _cursor_).
- Users can **_rotate_** camera when _cursor_ is **hidden**.
- Users can interact with UI when _cursor_ is shown.

> By DEFAULT, _cursor_ is **hidden**.

## Mouse Button Controls
- Click `Mouse Secondary` button to switch following target.
  > while in [[Walk-Through|Camera Mode#Walk-Through Mode]] mode with the _[[manual target switch|Configurations#Manual Target Switch]]_ option on.
- Click `Mouse Middle` button to [reset](#Reset) the camera back to default setting.
