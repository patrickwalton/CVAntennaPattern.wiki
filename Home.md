# CVAntennaPattern
Contributors: Patrick Walton

Language: Python

Package Dependencies: OpenCV 3.4, NumPy, SciPy 

## Vision
Custom antennas are important to scientific, experimental, and hobby work when available commercial antennas lack required band and performance. ANSYS High Frequency Simulation Software (HFSS) is a popular tool for modeling performance of antenna designs, but most custom antenna developers stop there. Typical validation of the antenna performance, including the antenna pattern, requires a bulky patchwork of tools that discourage developers from doing more than relying on their HFSS results. The vision for CVAntennaPattern is to enable antenna pattern measurement using only a smartphone camera paired with a software defined radio (SDR). It is hoped that future smartphones will include SDRs, further simplifying the measurement process.

## Status Summary
This repository extracts pose information from a video and integrates it with a sequence of radio signal power values. The repository outputs the input video with tracked points overlain and an image plot of the antenna pattern. As the program runs, it also animates the variation in pose and the corresponding plot points of the antenna pattern. To date, testing of this repository on the sample videos yields mixed results, suggesting an improved approach to recovering pose from motion is required. 

This wiki describes the current methods for pose recovery, signal power measurement, and their integration to produce the antenna pattern plot. The results and current limitations of CVAntennaPattern are presented. Attempted alternate methods and future alternate methods are also suggested. Specific issues, those not having to do with the overriding algorithm for pose recovery, are logged in GitHub's issues section.

## Implementation
This repository uses OpenCV's calib3d module for pose recovery, rtl-sdr for measurement of the signal power, NumPy for data management and integration, and OpenCV's drawing and display features for plotting the image. The main file is project.py, which manages the input video vile, updates the tracker object, and, optionally, can produce the camera matrix using a second video of motion over a checkerboard. Pose from motion is primarily handled by the tracker class, which uses the Point class to organize points and the Pose class to organize and update pose. Power collection is currently done separately, but read from CSV and managed in the Power class. Incidental to development, plotting is handled by the Pose class.

### Pose Recovery
After calibration (only done if no camera matrix is provided), Project.py manages the input video, initializing a tracker object and updating it with each step. The Tracker object returns the input video frame, with tracked points and their optic flow added. On initialization, the Tracker object, finds tracking points using OpenCV's Harris Corner Detector, cv2.goodFeaturesToTrack, and creates a corresponding list of Point objects. Due to occlusion while circling around the antenna, points on the antenna remained stationary, at the edge of the antenna, when they should have traveled. To mitigate this, a mask is used with cv2.goodFeaturesToTrack to prevent points from being selected at the center of the image. At each step, the Tracker object finds these points in the next frame, using cv2.calcOpticalFlowPyrLK. Points that left the frame or entered the center are replaced, again using cv2.goodFeaturesToTrack.

The Tracker object also initializes a Pose object and updates it with each time step. The Pose object


### Signal Power Measurement

### Data Integration

## Results and Limitations

## Alternate Methods

### Attempted Alternate Methods

### Future Work