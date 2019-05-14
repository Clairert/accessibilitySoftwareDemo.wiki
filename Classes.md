Decription of each class and how it is used.
Further documentation is located at the [gazetoolbar wiki](https://github.com/accessibilitysoftwarehub/OpenSourceWindowsGazeControl/wiki/Classes)

--
### DemoHome [](https://github.com/Clairert/accessibilitySoftwareDemo/wiki/Classes/#DemoHome)

**Purpose:** To display information about various aspects of Otago Polytechnic to the user. Also to create a Paint class when needed.

**How it works:** Currently all the information is stored in panels. On start up, the panels are all sized correctly then moved to a location off screen. When a button is pressed on the home screen, the homes creen panel and selected panel are switched from off screen and on screen. The behaviour map requires this. If panels are hidden or minimized the buttons are still active.
When the paint button is selected then a new paint class is created and opened.


<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---
### Paint [](https://github.com/Clairert/accessibilitySoftwareDemo/wiki/Classes/#Paint)

**Purpose:** To create lines on a canvas following users' eye movements and to specify the parameters of each line.

**How it works:** Line thickness, shape and colour are stored in parameters. These parameters can be changed according to panels on the screen. When the paint button is selected a customDataStream starts. A new paintline is created and the customDataStream begins logging the points where the user is looking. These points are stored in a temporary paintline. When the paint button is pressed again or one of the customisation panels are selected the customDataStream stops and drawing is turned off. The paintline is stored until a new paintline is started. When a new paintline is started the previous line is stored in a list of lines. This is to make the undo button work easier.


<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---
### PaintLines [](https://github.com/Clairert/accessibilitySoftwareDemo/wiki/Classes/#PaintLines)

**Purpose:** To store information about a paintline and draw it to a canvas.

**How it works:** When a paintline is created a brush is created with the colour, thickness. 
The add funtion adds a new point to a list to be drawn. In the draw method it goes through the list of points, then checks the shape before drawing it to the canvas. 

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---
### CustomFixationDataStream [](https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/wiki/Classes/#CustomFixationDataStream )
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/CustomFixationDataStream.PNG" align="right">

**Purpose:** Provide stream of data that contains information about where a user's gaze is fixating on screen.

**How it works:** This class is driven on a typical coordinate data stream that comes from an eye tracker containing a x and y coordinate and a timestamp. As Events are fired from the stream of normal coordinates a ring bugger of the x and y coordinates is continually filled. At each event The average gaze location is worked out as well as the variance from the average. When the average is subtracted from the variance it gives the value of the standard deviation, If the standard deviation is 0 for the x axis the current gaze is not moving horizontally the same is true for the y axis except it means the gaze is not moving vertically. The standard deviation of the gaze is checked against a threshold, if below that threshold on both axis, the users eyes are typically not moving it it can be determined that user is starting to fixate on an area on the screen. If the beginning of a fixation is detected, the CustomFixationDataStream will move into a Beginning Fixation state and raise and event with the average gaze location coordinates, a timestamp, and the type of CustomFixationEvent which is EFixationStreamEventType.Start. If the standard deviation of the gaze stays below the threshold the the CustomFoxationDataStream will continue to raise events with the fixation type of EFixationStreamEventType.Middle, This continues until the  gaze moves and the standard deviation goes above the set threshold. From these events fixations can be determined, this work is carried out by the FixationDetection class.

The CustomFixationClass can be tuned by changing the values of xFixationThreshold, yFixationThreshold and Buffersize. Lowering the fixation the Threshold values makes it less likely for fixations to be detected. Lowering the buffersize makes fixations quicker to detect but also as this data is used for drawing current onscreen gaze, it makes this animation jerky.

<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/CustomFixationEventArgs.PNG" align="right">

<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/EfFixationStreamEventType.PNG" align="right">

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---
