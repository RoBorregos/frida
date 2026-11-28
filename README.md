# FRIDA

FRIDA (**F**riendly **R**obotic **I**nteractive **D**omestic **A**ssistant) is the domestic service robot of [RoBorregos](https://athome.roborregos.com/), the robotics team of Tecnológico de Monterrey, built to compete in RoboCup@Home. It receives guests, follows people, understands spoken commands, and finds, picks and places household objects.

<p align="center"><img src="images/frida.jpg" alt="FRIDA" width="320"></p>

## The robot

- **Platform:** an xArm 6 on a custom omnidirectional base with four mecanum wheels, two NVIDIA Jetson AGX Orin, a ZED2 camera on the end effector, two RPLIDAR C1, a microphone array and a display.
- **Software:** ROS 2 Jazzy, split into vision, HRI, manipulation and navigation modules, each in its own Docker container and connected over CycloneDDS.
- **Manipulation:** MoveIt 2 with a geometric grasp generator that fits primitives to each object, heatmap-based placing, and a custom soft gripper with 3D-printed TPU fingers.
- **Perception:** face recognition, pose estimation and person re-identification, plus an object detector trained from short phone videos with an automatic dataset pipeline.
- **Interaction:** local speech recognition, wake word, text-to-speech, and a language model that turns commands into executable plans.
- **Navigation:** Nav2 with SLAM Toolbox and MPPI on the omnidirectional base, whose STM32 firmware keeps odometry and stops safely independently of ROS.

## Repositories

| Area | Repository |
|---|---|
| Software (ROS 2, all modules) | [home2](https://github.com/RoBorregos/home2) |
| Object dataset pipeline | [home-pipelines](https://github.com/RoBorregos/home-pipelines) |
| Omnidirectional base firmware | [home-custom-base](https://github.com/RoBorregos/home-custom-base) |
| Omnidirectional base CAD | [FRIDA-CAD](https://github.com/RoBorregos/FRIDA-CAD) |

## Usage

```bash
git clone --recursive https://github.com/RoBorregos/frida
git submodule update --remote  # move every submodule to the latest main
```

Each submodule tracks the `main` branch of its repository and keeps its own license.
