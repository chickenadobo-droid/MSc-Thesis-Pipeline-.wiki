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

_Please enter the arena type for this session._
_Valid options are: "OpenField", "Sleepbox", "Track", "Mixed (Sleepbox + Track)"_
_Enter Arena Type: Mixed (Sleepbox + Track)_

_Click on the vertices of the polygon to define the area._
_For best results, select points in a clockwise order._
_Press Enter after the last point to finish._

<img width="1018" height="854" alt="image" src="https://github.com/user-attachments/assets/ca710f11-56d2-4e9a-b9a2-bcdce5847dd6" />

_Is the sleepbox a circle or a polygon? (c/p): c_
_Click at least 3 points on the circumference of the circle._
_Press Enter after the last point to finish._

This plot is a simple inpolygon call on the outer perimeter (red), as well as the sleepbox circle (green):

<img width="541" height="413" alt="image" src="https://github.com/user-attachments/assets/7ff55530-710b-49e0-bd29-3d981f2ee8eb" />

This is with the added inner perimeter of the track:

<img width="526" height="412" alt="image" src="https://github.com/user-attachments/assets/c8a8c747-ee3a-4e45-9f4a-f5ef039fe7ba" />

**Cleaned Position Data with User-Defined Track and Sleepbox Spatial Masks:**

<img width="804" height="619" alt="image" src="https://github.com/user-attachments/assets/aaf8652f-42b6-4cb9-ba64-6592ee6dfa3f" />

4. Plot x(px) vs y(px) to check data is clean 

<img width="789" height="631" alt="image" src="https://github.com/user-attachments/assets/ee93b578-89e2-4b5b-8981-61e29c8e4b31" />

<img width="351" height="838" alt="image" src="https://github.com/user-attachments/assets/b2d6c6b8-a834-45c9-b505-367da89cf94e" />


Although spatiotemporal masks reduced long lines in the scatter plot significantly, the remaining ones indicate presence of tracking errors, likely caused by dropouts in the light diode recordings.

Fix: filter out large jumps from position data before plotting or performing any further analyses by identifying points where the distance between consecutive samples exceeds a reasonable threshold.

5. Plot x and y pixel position over time  

Here is the x and y pixel position split by sleepbox (red) and track (blue). Interpolation has made NaNs join together points when animal was not on track or not in sleepbox, so no missing data.

<img width="1610" height="890" alt="image" src="https://github.com/user-attachments/assets/df4de5c6-ef57-4bf1-8ea1-c91b2f21edbb" />

Time-Occupancy Plot:

<img width="960" height="678" alt="image" src="https://github.com/user-attachments/assets/a6196fcf-498d-4c6d-b631-8d039ba2fd9c" />
Darker shades of blue represent where the animal spent the most time on the track, dark red is the relative time the mouse spent in each part of the sleepbox. 

# Finally: Pixel to cm conversion:

The Pixel to cm conversion factor is derived from calculating the linear track distance in pixels (defined by user input again), divided by the actual track length in cm (100cm) by the pixel length

<img width="1057" height="856" alt="image" src="https://github.com/user-attachments/assets/b44dffdc-b53e-4d5a-9e8e-45ace4ef1ec7" />

Track centreline length: 431.7 pixels
Track real length: 100cm 
100/431.7 = 0.2317
Conversion ratio: 0.2317 cm/pixel
