# ExoSystem Project

ExoSystem is a 6G-life research project on connected wearable robotics. We are building a software ecosystem for upper- and lower-limb exoskeletons, with reusable tools for device integration, session monitoring, and interactive applications. We share our architecture and documentation to give other teams a starting point for their own prototypes.

[![Documentation](https://img.shields.io/badge/Documentation-1f6feb?style=for-the-badge&logo=readthedocs&logoColor=white)](https://exosystem-project.github.io/modexo-ros2-docs/) [![Linux Downloads](https://img.shields.io/badge/Linux%20Downloads-238636?style=for-the-badge&logo=linux&logoColor=white)](https://exosystem-project.github.io/modexo-ros2-docs/downloads/) [![GitHub Releases](https://img.shields.io/badge/GitHub%20Releases-24292f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ExoSystem-Project/modexo-ros2-docs/releases)

## What we have built

The current ExoSystem demonstrator integrates exoskeleton telemetry, a web-based clinician dashboard, and a serious game. Development and testing used **EduExo hardware and ModExo prototypes**. **ModExo hardware is still in development.**

| Component | Role |
| --- | --- |
| **ROS 2 Orchestrator** | Receives device telemetry, distributes it through ROS 2 Jazzy, and coordinates session recording and export. |
| **Clinician Dashboard** | Displays live telemetry, supports operator requests to adjust robotic assistance, and provides access to recorded sessions. |
| **Serious Game** | Uses exoskeleton movement as input for interactive exercises in Unity and could be adapted for future use in rehabilitation. |

## From a demonstrator to an ecosystem

The network carries telemetry and operator requests, enabling remote supervision and analysis. The embedded controller handles safety-critical control locally on the device.

Our goal is to reuse the communication, monitoring, and application layers across upper- and lower-limb devices. Each device has its own sensing, actuation, calibration, and safety requirements. We hope that documenting these interfaces and design decisions helps others build and evaluate connected exoskeleton systems.
