# CVAntennaPattern
Contributors: Patrick Walton

_Additional Contributors Welcome_

Language: Python

Package Dependencies: OpenCV 3.4, NumPy, SciPy 

## Vision
Custom antennas are important to scientific, experimental, and hobby work when available commercial antennas lack required band and performance. ANSYS High Frequency Simulation Software (HFSS) is a popular tool for modeling performance of antenna designs, but most custom antenna developers stop there. Typical validation of the antenna performance, including the antenna pattern, requires a bulky patchwork of tools that discourage developers from doing more than relying on their HFSS results. The vision for CVAntennaPattern is to enable antenna pattern measurement using only a smartphone camera paired with a software defined radio (SDR). It is hoped that future smartphones will include SDRs, further simplifying the measurement process.

## Summary
This repository extracts pose information from a video and integrates it with a sequence of radio signal power values. The repository outputs the input video with tracked points overlain and an image plot of the antenna pattern. As the program runs, it also animates the variation in pose and the corresponding plot points of the antenna pattern. To date, testing of this repository on the sample videos yields mixed results, suggesting an improved approach to recovering pose from motion is required. 

This wiki describes the current methods for pose recovery, signal power measurement, and their integration to produce the antenna pattern plot. The results and current limitations of CVAntennaPattern are presented. Attempted alternate methods and future alternate methods are also suggested. Pose recovery faults and minor issues are further logged in GitHub's issues section for clarity to interested collaborators.

## Implementation
This repository uses OpenCV's calib3d module for pose recovery, rtl-sdr for measurement of the signal power, NumPy for data management and integration, and OpenCV's drawing and display features for plotting the image. The main file is project.py, which manages the input video vile, updates the tracker object, and, optionally, can produce the camera matrix using a second video of motion over a checkerboard. Pose from motion is primarily handled by the tracker class, which uses the Point class to organize points and the Pose class to organize and update pose. Power collection is currently done separately, but read from CSV and managed in the Power class. Incidental to development, plotting is handled by the Pose class.

### Pose Recovery
After calibration (only done if no camera matrix is provided), `Project.py` manages the input video, initializing a tracker object and updating it with each step. The Tracker object returns the input video frame, with tracked points and their optic flow added. On initialization, the Tracker object, finds tracking points using OpenCV's Harris Corner Detector, `cv2.goodFeaturesToTrack`, and creates a corresponding list of Point objects. Due to occlusion while circling around the antenna, points on the antenna remained stationary, at the edge of the antenna, when they should have traveled. To mitigate this, a mask is used with `cv2.goodFeaturesToTrack` to prevent points from being selected at the center of the image. At each step, the Tracker object finds these points in the next frame, using `cv2.calcOpticalFlowPyrLK`. Points that left the frame or entered the center are replaced, again using `cv2.goodFeaturesToTrack`.

The Tracker object also initializes a Pose object and updates it with each time step. On initialization, the Pose object sets a starting position and rotation. The starting position is assumed to be 20 "pixels" from the object. The starting rotation is the transformation between the world coordinate frame, with x and y horizontal, and z vertical, and the camera coordinate frame, where z is out of the camera frame, x is to the right, and y is down. At each step, the Pose object uses the tracked points to find the new rotation and translation using `cv2.findEssentialMat` and `cv2.recoverPose`. These are combined into a homogeneous transformation matrix as [R | t] with `[[0, 0, 0, 1]]` concatenated as a fourth row.

### Signal Power Measurement
Currently, the Power object reads in a CSV of signal power values. To collect these values, insert an RTL-SDR to the USB-drive of your device, install rtl-sdr, and run the following in Linux Command Line:

`rtl_power -f 914.5M:915.5M:10k -g -10 -i 1s -e 30s antenna.csv`

Replace 914.5M:915.5M:10k with the bandwidth and sampling bin size matching your antenna. This function integrates power from 1 second samples for 30 seconds with low gain.

On initialization, the power object reads the CSV with power values, converts the power values to be relative, down from the max value, and stores them in a NumPy array.

### Data Integration
Since plotting is currently handled by the Pose object, this object handles the integration of the power and pose values internally. `Pose.draw()` creates a plot frame with the R-G-B lines corresponding to the X-Y-Z axes of the camera frame, transformed into the world frame. World frame X-Y axes and signal power dB scales are added to this plot. At each step, the camera frame axes are multiplied by the homogeneous transformation matrix resulting from the pose recovery at that step to help the user visualize the estimated pose. 

Due to issues with position estimation, the position at each step is assumed to be `[[0, 0, 0]].T`. Thus, only the rotation is applied to the camera frame axes. To integrate the power, at each step, a dot is drawn, projected in the direction of the z-axis of the camera-frame, scaled according to the power level.

## Results and Limitations
As mentioned above, the current implementation has issues with pose recovery. When testing on the Sundial.mp4 sample video, camera frame y-axis stays mostly down (into the plot frame), but rotation proceeds at more than twice the actual rate, causing the measurements to loop over on themselves, as shown in the plot below:

![Antenna Pattern Plot. Signal power data paired with sample video pose.](https://image.ibb.co/iBfcUH/Antenna_Pattern.jpg)

When testing on the sample videos captured in conjunction with antenna signal power measurement, the performance was further degraded, apparently by the introduction of some off-axis rotation near the beginning. After that, rotation apparently proceeds at more than twice the actual rate, but around a new axis.

![Antenna Pattern Plot. Signal power paired with corresponding antenna video pose.](https://image.ibb.co/byZAic/Antenna_Pattern1.jpg)

## Alternate Methods

### Attempted Alternate Methods
Mark's method
Kalman Filtering

### Future Work
Better tracking
Fix Python recoverPose