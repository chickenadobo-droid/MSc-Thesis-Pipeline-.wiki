Here are all the plots from each step of the PositionExtraction code.

# **Extract Raw Position Data from .VT file**

1. ExtractOneSession: 
![animal1position1](https://github.com/user-attachments/assets/904a28c5-0dd9-44a4-b858-f5c901631355)

Lots of jumps and points outside the track and sleepbox picked up - Needs fixing. 

2. ExtractOneSessionFromTargets

ExtractFromTargets.m function allows you to choose your own LED (brightest / centroid) instead of just using Neuralynx’s x,y which is better

![animal1position1Targets](https://github.com/user-attachments/assets/ddd332f4-e2c0-4b44-a457-81703cfffc26)

# **Next step: Cleaning the Data**

3. DrawTrackandSleepboxOneSession

This bit defines track's 'U' shape and Sleepbox polygons to clean the data

**User instructions: **

Please enter the arena type for this session.
Valid options are: "OpenField", "Sleepbox", "Track", "Mixed (Sleepbox + Track)"
Enter Arena Type: Mixed (Sleepbox + Track)

Click on the vertices of the polygon to define the area.
For best results, select points in a clockwise order.
Press Enter after the last point to finish.

Is the sleepbox a circle or a polygon? (c/p): c
Click at least 3 points on the circumference of the circle.
Press Enter after the last point to finish.

This plot is a simple inpolygon call on the outer perimeter (red), as well as the sleepbox circle (green)
<img width="541" height="413" alt="image" src="https://github.com/user-attachments/assets/7ff55530-710b-49e0-bd29-3d981f2ee8eb" />


