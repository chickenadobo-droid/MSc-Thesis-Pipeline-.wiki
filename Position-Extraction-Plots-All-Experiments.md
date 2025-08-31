# Position Extraction Pipeline

## Here is a runthrough of the GUI spatial and temporal cropping tools used for the raw position processing pipeline, followed by the outputs.

### Mixed Session (Sleepbox + Track)
<img width="815" height="741" alt="image" src="https://github.com/user-attachments/assets/55891475-655a-4bdb-9cf4-b107f407fc90" />

_Total sessions found: 34_

_=== Processing 1/34: B5 - mouseB5_CNO_091412_day1 ===_

_Please enter the arena type for B5 - mouseB5_CNO_091412_day1:_
_Valid options: "OpenField", "Sleepbox", "Track", "Mixed (Sleepbox + Track)"_
_Enter Arena Type: Mixed (Sleepbox + Track)_
_Excluded 14 velocity outliers (>200 cm/s) from z-score calc_
_Saved: C:\Users\abbim\OneDrive - University College London\Documents\MSc\ResearchProject\MATLAB\TetrodeAnalysis\RawBehaviouralAnalysis\PositionExtraction\B5\mouseB5_CNO_091412_day1\position_extracted.mat_

### Sleepbox Sessions

<img width="1019" height="622" alt="image" src="https://github.com/user-attachments/assets/70a456ea-ccb7-4a6e-b650-5d6d0ce76145" />

<img width="761" height="615" alt="image" src="https://github.com/user-attachments/assets/6fef50cd-54da-4352-b7dc-ad2c8df7efe2" />


### Open Field Sessions (Mouse B7)

<img width="814" height="624" alt="image" src="https://github.com/user-attachments/assets/a8813a24-f3fa-49db-9a40-d09bd3f0ceb8" />


# Once Extracted, here are some representative plots of extracted positions (x_px vs y_px) for each Arena Type

### Sleepbox - Okay but needs some cleaning

<img width="764" height="595" alt="image" src="https://github.com/user-attachments/assets/0662c12c-6b5f-4556-84cc-a9dfe5765b70" />


### Track - some big errors

<img width="751" height="604" alt="image" src="https://github.com/user-attachments/assets/4208945e-9af7-4902-b51d-22bee94db89c" />


<img width="742" height="605" alt="image" src="https://github.com/user-attachments/assets/659f8867-85c3-401b-b3f4-2ced757aa57f" />


### Open Field - Mostly okay

<img width="733" height="592" alt="image" src="https://github.com/user-attachments/assets/9c106922-0fe0-44a9-9754-6e83068cd57b" />

<img width="731" height="598" alt="image" src="https://github.com/user-attachments/assets/f73d3ea4-9c4f-4070-a78d-a88b77161fc0" />

## Plots for cm space

<img width="1016" height="834" alt="image" src="https://github.com/user-attachments/assets/c09a434e-b06b-4a7c-8fa3-db2d115186a5" />

<img width="766" height="612" alt="image" src="https://github.com/user-attachments/assets/83511c21-d06a-40dd-ab61-a5938e0c81e7" />


Although the cleaning in the extraction code did an okay job of cleaning things up, the interpolation for long time gaps with NaNs has resulted in two positions far apart being connected by a line. This might skew speeds (make them very fast) so needs another step of cleaning. Some plots are fine whilst others are messier.

# Cleaning the Position Data 

## 1. Adding mutually exclusive masks (can either be in sleepbox or in track, not both)

<img width="552" height="434" alt="image" src="https://github.com/user-attachments/assets/5d940445-98f4-4f88-8079-ce79916197f3" />

The remaining long straight streaks are either inside-region “teleports” (big step jumps) and/or interpolation over long gaps

## 2. Cropping track and sleepbox epochs in time 

<img width="1581" height="855" alt="image" src="https://github.com/user-attachments/assets/0b10c19d-1b36-4740-921d-e4a88657d4a7" />

<img width="1599" height="880" alt="image" src="https://github.com/user-attachments/assets/6384f057-d8f3-42a5-acc9-8fcdf70f65d7" />

There are large spikes between either arena type in mixed sessions that are not relevant - likely leading to those spikes we saw earlier in the x/y position plots.

### Crop In Time Function

Example manual GUI selection process for one mixed-session experiment:

<img width="1706" height="872" alt="image" src="https://github.com/user-attachments/assets/f854a7c5-e5fe-4038-b1f1-4240b9e85fdb" />

<img width="1677" height="880" alt="image" src="https://github.com/user-attachments/assets/6bbc833e-ccb6-443e-a04c-cba0d748d3cd" />

This function allows user inputs to select what timepoints mouse was on track, how many exposures, and when it was in sleepbox and how many exposures and adds to the position struct.
  _Track indices: 119407 points_
  _Track timestamps: 119407 points_
  _Sleepbox indices: 82075 points_
  _Sleepbox timestamps: 82075 points_

.... And for sleepbox only sessions:
<img width="795" height="627" alt="image" src="https://github.com/user-attachments/assets/7edea47f-4681-4d09-ba1c-4e26321a7aef" />

And Finally Open Field Sessions

<img width="1625" height="866" alt="image" src="https://github.com/user-attachments/assets/b70721fa-a8fc-4042-aaff-0a5fe7e68daa" />

# The exciting part... plotting x/y pixel position after temporal cropping!

et voila - the position data is officially clean and ready to use in analyses :-)

### Mixed (Sleepbox + Track)

<img width="1577" height="853" alt="image" src="https://github.com/user-attachments/assets/fa96ac1d-13a8-4706-a2a2-52bb3f7a22c9" />

<img width="777" height="489" alt="image" src="https://github.com/user-attachments/assets/4a02a103-ac0a-4375-a75c-6f2acdf5e168" />

### Sleepbox Only 

<img width="804" height="622" alt="image" src="https://github.com/user-attachments/assets/d4fcf3e5-2c5e-4c68-86e7-0f6ab9b58615" />

### Open Field (also likely contains a sleepbox inside but unclear on exact location so kept as one spatial continuous dataset)

<img width="1446" height="837" alt="image" src="https://github.com/user-attachments/assets/21b2c444-70a8-484c-8783-b395240e1011" />

