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

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/CreateTargetPoint.png]]


Then the position of the calibration points need to be defined:
-	For the Target Point enter the xyz coordinates by clicking on the Target Point and entering coordinates in the Details Tab under Transform / Location
-	**Important**: In order to achieve an exact room calibration, the position of the Target Point in the virtual room needs to be at _the exact same position_ where the motion controller will be placed in the real room.
-	We advice to use a fixed calibration board (see blueprints here, and paper here) that allows to place the controller at an exact position. Then measure the distance to surrounding landmarks, e.g. walls and floor (for instance by using a laser measurement device) and adjust the location of the Target Point so that it is at the exact same relative distances to the same landmarks (e.g virtual walls and floor)

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/LocationTargetPoint.png]]

## Reference point in real room
The room orientation is defined by a vector spanned between a reference point and the calibration point. The “forward” direction of the room is then defined as the direction of this vector (a rotation can be applied). 
Therefore, the position of the reference point needs to be defined in the real room. We recommend to place the reference point, so that the vector between reference point and calibration point is either parallel or perpendicular to the forwards direction. If the vector is not the forward direction the Yaw parameter needs to be set in the function to account for the difference.
This figures explains how different configurations of reference point (ref point) and calibration point (calib point) result in different Yaw values:

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/calib_reference_config.png]]

## Optional: Validation Points

If one wants to get metrics of the fit between real and virtual room additional validation points can be tested. These points need to be created first.
The same procedure applies as for the calibration point. The plugin function returns the angular deviation and distance between the valiudation point in VR and the position of the motion controller.

## Add Motion Controller Pawn to Level

* To access the functions the VR motion controller pawn needs to be added to the level:
* In the Content Browser navigate to the “RoomCalibration Content/VirtualRealityBP/Blueprints” folder
* Add the “Motion Controller Pawn” to the Level per Drag-and-Drop. 
* The Location of the Motion Controller Pawn is not important as it will be set during the calibration procedure.

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/AddMotionControllerPawn.png]]

# 4. Calibration Procedure 

## Unreal Level Blueprint
-	Go to the Level Blueprint
-	Drag-and-Drop the MotionControllerPawn from the Level into the Level Blueprint
-	Darg-and-Drop the Calibration Point from the Level into the Level Blueprint
-	From the MotionControllerPawn drag the Function “RoomCalibration”
-	Connect the Calibration Point to the Input Calibration Point
-	As Yaw parameter, enter the angular deviation between the vector between reference point and calibration point and the room forward direction (See above)
-	Add an Event to start the calibration, e.g. a button press on the keyboard

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/Blueprint_RoomCalib.png]]


## Start Calibration Procedure
-	Start the VR Level
-	Place the Motion Controller on the **reference point position in the real room**
-	Execute the Room Calibration Function (e.g. via button press, in this example “1”)
-	Place the Motion Controller on the **calibration point position in the real room**
-	Execute the Room Calibration Function a second time (e.g. via button press, in this example “1”)
-	Done – the virtual room should now be aligned to the real room

# 5.	Evaluation

## Unreal Level Blueprint

-	Go to the Level Blueprint
-	Drag-and-Drop the MotionControllerPawn from the Level into the Level Blueprint
-	Drag-and-Drop the Validation Point from the Level into the Level Blueprint
-	From the MotionControllerPawn drag the Function “Validate Calibration”
-	Connect the Validation Point to the Input “Validation Point”
-	Add an Event to start the calibration, e.g. a button press on the keyboard
-	The function creates two outputs:

Diff = Distance between position of validation point and position of motion controller in centimeter
Angle = Deviation in rotation between validation point and motion controller (on xy-plane) in degree
The outputs can be written on the screen or in a logfile (function not included)

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/Blueprint_Validation.png]]


## Start Evaluation Procedure
-	Start the VR Level
-	Place the Motion Controller on the **validation point position in the real room**
-	Execute the Validation Function (e.g. via button press, in this example “2”)
-	Done – The Variables “Diff” and “Angle” are now set

# 6. Place Movable Object

An additional function was included that allows to place an object on the current position of the motion controller.

## Requirements
* 	A movable object needs to be included in the Level
* 	Example: Cube
* 	Select a cube in the “Place Actors” Tab and place it via drop-and-drag in the level
* 	Select the cube (name, e.g. MyObject) and select “Movable” under Details/Transform/Mobility

[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/MovableActor.png]]


* 	A Button Press of the controller needs to be defined as event
* 	In the Unreal Editor go to Edit/Project Settings/Input
* 	Under Bindings go to Action Mappings and add one via “+”
* 	Name new Action Mapping: E.g. Confirm Object
* 	Under key value select a button:E.g. HTC Vive: Vive (R) Trigger (button at index finger of the VIve Motion controller)


## Unreal Level Blueprint
-	Go to the Level Blueprint
-	Drag-and-Drop the MotionControllerPawn from the Level into the Level Blueprint
-	Drag-and-Drop the movable object from the Level into the Level Blueprint
-	From the MotionControllerPawn drag the Function “Place Object”
-	Connect the movable Object to the Input “Object”
-	Add the InputAction Confirm Object (see above, right-click and search for “confirm object”)
-	Connect the Input Action “Pressed” to the execute node of the “Place Object” function


[[https://github.com/LeKro-vr/RoomCalibration_UE/blob/master/figures/Blueprint_MoveObject.PNG]]

## Start Object Placement
Every Time the button that has been defined as “Confirm Object” is pressed, the movable object is placed at the current location of the motion controller.
Note that the object keeps it’s original rotation (rotation could be added as well, in this case the “Place Object” function needs to be modified: In the function, exchange SetActor Location with SetActorTransform and enter GetWorldTransform from the Motion Controller into the input “New Transform”).

