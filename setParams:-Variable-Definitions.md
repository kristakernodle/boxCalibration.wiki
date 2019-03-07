
Variable | Definition | Default Parameter
------------ | ------------- | -------------
allParams.calImageDir | Directory where all calibration images are collected | ~/Desktop/
allParams.camParamFile | Directory where the camera parameters file is located. Camera parameters file should be .mat. | ~/Desktop/
allParams.saveMarkedImages | Boolean value. Set to 'true' for marked images (.png) to be saved in a markedImages directory. | true
allParams.markRadius | | 5
allParams.colorList | | {'red','green','blue'}
allParams.markOpacity | | 1
allParams.makeWorldPts_fig | | true
allParams.threshStepSize | | 0.01
allParams.diffThresh | | 0.1
allParams.maxThresh | | 0.2
allParams.minDirectCheckerboardArea | | 5000
allParams.maxDirectCheckerboardArea | | 25000
allParams.minMirrorCheckerboardArea | | 5000
allParams.maxMirrorCheckerboardArea | | 20000
allParams.maxDistFromMainBlob | | 200  
allParams.minSolidity | | 0.8
allParams.SEsize | | 3
allParams.ROIs | Regions of interest for the checkerboards. | [700,270,650,705; 750,1,600,325; 1,400,350,500; 1700,400,340,500];
allParams.mirrorOrientation | Location of mirror views. | {'top','left','right'}
allParams.direct_hsvThresh | | [red; green; blue]: <br> [0,0.1,0.9,1,0.9,1; 0.33,0.1,0.9,1,0.9,1;            0.66,0.1,0.9,1,0.9,1];
allParams.mirror_hsvThresh | | [red; green; blue]: <br> [0,0.1,0.85,1,0.85,1; 0.30,0.05,0.85,1,0.85,1;            0.60,0.1,0.85,1,0.85,1];
allParams.boardSize | Checkerboard size | [4 5]
allParams.cb_spacing | Real world grid spacing in mm. | 4
