<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Mansi Singh. I don't manipulate people. Just robots. MS Robotics, Boston University." width="100%">
</picture>

<p align="center">
  <a href="https://singhmansi.me"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mansi-singh-924b05240/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:mansisg@bu.edu"><b>mansisg@bu.edu</b></a>
</p>

I spent about 2.5 years putting FANUC and Yaskawa robots on glass production lines. Then I wanted to know how a robot decides what to do, so I came to Boston University for an MS in robotics. I graduate in January 2027 and I'm looking for full-time work in robot perception and manipulation.

## How robots think, and where I've worked

| Stage | What I built |
|:--|:--|
| **1. Sense** | Meter-reading model on an ESP32-CAM, IIT BHU<br>**98.68% accuracy**, with an [open dataset](https://dx.doi.org/10.21227/zhbq-8c19) |
| **2. Understand** | [Ghost-Free SLAM](https://github.com/Mansi-1120/Ghost-free-slam), localization around moving people<br>**92.2% lower trajectory error** |
| **3. Decide** | [SortiBot](https://github.com/Mansi-1120/sortibot-simulation), from camera image to pick command in ROS 2<br>**Metal, plastic and paper or wood**, simulated in Gazebo |
| **4. Act** | Robot grippers and furnace automation, Asahi India Glass<br>**600 to 900 units per shift** |

## Featured: Ghost-Free SLAM

<p>
  <img src="assets/slam-original.jpg" width="49%" alt="Camera frame with a person walking past a desk">
  <img src="assets/slam-masked.jpg" width="49%" alt="The same frame with the person masked out">
</p>

People walking through a scene make ORB-SLAM3 drift away from the camera's real path. We mask them out with YOLO26 before it sees the frame.

| TUM `walking_xyz` | Trajectory error |
|:--|--:|
| ORB-SLAM3 alone | 0.341 m |
| With masking | **0.027 m** |

I led the team of five and worked on reprojection, ORB-SLAM3 integration and error analysis. We're now extending it with Prof. Andrew Wood. **[See the code and all results](https://github.com/Mansi-1120/Ghost-free-slam)**

## Research

**MS thesis, Morphable Biorobotics Lab, with Prof. Tommaso Ranzani.** A soft, octopus-inspired manipulator for underwater manipulation. I designed and fabricated the tapered arm and the pincer. Defended in December 2026.

## Toolkit

| Stage | Tools |
|:--|:--|
| **Sense** | OpenCV, RGB-D cameras, ESP32, Arduino, force and pressure sensors |
| **Understand** | PyTorch, TensorFlow, YOLO26, ORB-SLAM3 |
| **Decide** | Python, C++, ROS 2, MoveIt, Gazebo, MATLAB |
| **Act** | FANUC, Yaskawa, pneumatics, SolidWorks, Ansys |
