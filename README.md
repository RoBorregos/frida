# FRIDA

FRIDA (**F**riendly **R**obotic **I**nteractive **D**omestic **A**ssistant) is the domestic service robot of [RoBorregos](https://athome.roborregos.com/), the robotics team of Tecnológico de Monterrey, built to compete in RoboCup@Home. It receives guests, follows people, understands spoken commands, and finds, picks and places household objects.

<p align="center"><img src="images/frida.jpg" alt="FRIDA" width="320"></p>

## The robot

FRIDA is fully open source: software, firmware and hardware. It combines an xArm 6 with a custom omnidirectional base, runs ROS 2 Jazzy on two NVIDIA Jetson AGX Orin, and is developed by students across vision, HRI, manipulation and navigation. This repository references every project that makes up the robot as a submodule, so the whole system can be found and cloned from one place.

## Repositories

| Area | Repository |
|---|---|
| Software (ROS 2, all modules) | [home2](https://github.com/RoBorregos/home2) |
| Vision and language training pipelines | [home-pipelines](https://github.com/RoBorregos/home-pipelines) |
| Omnidirectional base firmware | [home-custom-base](https://github.com/RoBorregos/home-custom-base) |
| Omnidirectional base CAD | [FRIDA-CAD](https://github.com/RoBorregos/FRIDA-CAD) |

## Usage

```bash
git clone --recursive https://github.com/RoBorregos/frida
git submodule update --remote  # move every submodule to the latest main
```

Each submodule tracks the `main` branch of its repository and keeps its own license.
