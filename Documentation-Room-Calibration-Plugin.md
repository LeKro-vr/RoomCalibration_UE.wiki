Welcome to the RoomCalibration_UE wiki!


# 1. Install
The plugin needs to be added to the plugin folder of the Unreal Project.
For instance by cloning the repository into the correct folder.
In git bash:

`cd *MyProjectFolder*/plugins 

git clone https://github.com/LeKro-vr/RoomCalibration_UE.git
`

# 2.  Version
The toolbox works and was tested with Unreal Engine 4.27. 
We recommend to use this version.

# 3.  Set-Up

## Requirements and recommendations
-	To get exactly aligning rooms, the virtual room needs to have the same spatial dimensions as the real room. Rooms with different dimensions can only be matched with respect to rotation.
-	As positions in VR are referenced to positions in the real room, one needs a device which is tracked by the VR system and can be moved in the real room. We recommend to use a motion controller (the plugin currently uses the HTC Vive Motion Controller)
-	The tracked device (e.g. motion controller) needs to be placed at exact positions in the room. For optimal results, we recommended to use a calibration board (link), which allows to place the controller on a mount so that positions and rotation are fixed. 
-	Finally, the positions of the controller in the real room needs to be known. We recommend to use a laser measurement device to determine the positions relative to the walls and floor.


## Define Calibration Point
First, a calibration position needs to be created in the Unreal Level.
-	In the Unreal Editor, go to the “Place Actors” Tab
-	Search for “Target Point”
-	Add a Target Point to the Level by dragging it in the Viewport Window
-	We advice to give the point a unique name: e.g. “CalibPoint”

![[[figures/CreateTargetPoint.png](https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/CreateTargetPoint.png)]]





