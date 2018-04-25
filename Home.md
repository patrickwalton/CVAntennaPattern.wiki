# CVAntennaPattern
Contributors: Patrick Walton
Language: Python
Package Dependencies: OpenCV 3.4, NumPy, 

## Vision
The vision for CVAntennaPattern is to enable antenna pattern measurement using only a smartphone. This requires a camera and a software defined radio (SDR). This currently requires pairing a smartphone with an SDR via USB, but SDR-enabled smartphones may someday be possible.

## Status Summary
This repository extracts pose information from a video and integrates it with a sequence of radio signal power values. The repository outputs the input video with tracked points overlain and an image plot of the antenna pattern. As the program runs, it also animates the variation in pose and the corresponding plot points of the antenna pattern. To date, testing of this repository on the sample videos yields mixed results, suggesting an improved approach to recovering pose from motion is required. 

This wiki covers the current methods for pose recovery, signal power measurement, and their integration to produce the antenna pattern plot. The results and limitations of these methods are described. Attempted alternate methods and future alternate methods are also suggested.

## Implementation
This repository uses functions from the calib3d module of OpenCV for pose recovery, rtl-sdr for measurement of the signal power, NumPy for data management and integration, and OpenCV's drawing and display features for plotting the image.

### Pose Recovery

### Signal Power Measurement

### Data Integration

## Current Limitations
For the sample titled "Sundial.mp4", estimated pose is nearly accurate for pi radians, when the position stops changing 