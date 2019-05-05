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