# CVAntennaPattern
Contributors: Patrick Walton

## Vision
The vision for CVAntennaPattern is to enable antenna pattern measurement using only a smartphone. This requires a camera and a software defined radio (SDR). SDR-enabled smartphones aren't currently available, so currently that requires pairing a smartphone with an SDR via USB.

## Status Summary
This repository, implemented in Python, uses OpenCV to extract pose information from a smartphone camera feed. The camera feeds tested were captured by a user who walked around the antenna in conjunction with SDR measurements of relative signal power at the design frequency of the antenna.