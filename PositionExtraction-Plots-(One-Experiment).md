Here are all the plots from each step of the PositionExtraction code.

# **Extract Raw Position Data from .VT file**

1. ExtractOneSession: 
![animal1position1](https://github.com/user-attachments/assets/904a28c5-0dd9-44a4-b858-f5c901631355)

Lots of jumps and points outside the track and sleepbox picked up - Needs fixing. 

2. ExtractOneSessionFromTargets

ExtractFromTargets.m function allows you to choose your own LED (brightest / centroid) instead of just using Neuralynx’s x,y which is better

![animal1position1Targets](https://github.com/user-attachments/assets/ddd332f4-e2c0-4b44-a457-81703cfffc26)

# **Next step: Cleaning the Data**

3. Defining track's 'U' shape and Sleepbox polygons to clean the data


