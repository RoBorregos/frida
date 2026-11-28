# FRIDA

FRIDA (**F**riendly **R**obotic **I**nteractive **D**omestic **A**ssistant) is the RoboCup@Home robot of [RoBorregos](https://athome.roborregos.com/), the robotics team of Tecnológico de Monterrey. This repository gathers everything that makes up the robot: its software, the object dataset pipeline, the omnidirectional base firmware and the CAD.

<p align="center"><img src="images/frida.jpg" alt="FRIDA" width="320"></p>

## Contents

| Area | Repository | TDP section |
|---|---|---|
| Software (ROS 2, all modules) | [home2](https://github.com/RoBorregos/home2) | Architecture, Manipulation, Vision, HRI, Navigation |
| Object dataset pipeline | [home-pipelines](https://github.com/RoBorregos/home-pipelines) | Vision: Object Recognition |
| Omnidirectional base firmware | [home-custom-base](https://github.com/RoBorregos/home-custom-base) | Omnidirectional Base |
| Omnidirectional base CAD | [FRIDA-CAD](https://github.com/RoBorregos/FRIDA-CAD) | Omnidirectional Base |
| Gripper CAD | [GrabCAD](https://grabcad.com/library/gripper-soft-2) | Manipulation: Custom Gripper |
| Manipulation benchmark data | [home2/manipulation/benchmarks/2026-11](https://github.com/RoBorregos/home2/tree/main/manipulation/benchmarks/2026-11) | Manipulation: Experimental Validation |

Team Description Paper: [TDP-2027---RoBorregos-Home](https://github.com/RoBorregos/TDP-2027---RoBorregos-Home).

## Usage

```bash
git clone --recursive https://github.com/RoBorregos/frida
git submodule update --remote  # move every submodule to the latest main
```

Each submodule tracks the `main` branch of its repository and keeps its own license.
