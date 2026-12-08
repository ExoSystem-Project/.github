# ExoSystem Project

ExoSystem is a research project on connected wearable robotics. Our vision is a software ecosystem for upper- and lower-limb exoskeletons, where robotics researchers and developers can reuse tools for device integration, session monitoring, and interactive rehabilitation. We share the ModExo architecture and documentation to give others a starting point for their own prototypes.

## The current demonstrator

Developed within the **6G-life** project, the **ModExo/EduExo** demonstrator connects an upper-limb exoskeleton to a ROS 2 Orchestrator, a web-based clinician dashboard, and a rehabilitation game.

| Component | Role |
| --- | --- |
| **EduExo exoskeleton** | Measures movement and executes safety-critical control on its embedded controller. |
| **ROS 2 Orchestrator** | Bridges device telemetry into ROS 2 Jazzy, distributes it to the applications, and coordinates session recording and export. |
| **Clinician Dashboard** | Displays live telemetry and lets an authorized operator request adjustments to robotic assistance and review recorded sessions. |
| **Rehabilitation Game** | Uses exoskeleton movement as input for interactive exercises in Unity. |

## Networked applications and local safety

The network carries telemetry and operator requests and makes session data available for remote review and analysis. Safety-critical control runs on the device. This separation is intended to keep those functions available when connectivity degrades or is lost.

The upper-limb demonstrator is a starting point for the broader ecosystem. We aim to reuse the communication, monitoring, and application layers across devices. Each exoskeleton has its own sensing, actuation, calibration, and safety requirements.

## Explore ModExo
[![Documentation](https://img.shields.io/badge/Documentation-1f6feb?style=for-the-badge&logo=readthedocs&logoColor=white)](https://exosystem-project.github.io/modexo-ros2-docs/) [![Linux Downloads](https://img.shields.io/badge/Linux%20Downloads-238636?style=for-the-badge&logo=linux&logoColor=white)](https://exosystem-project.github.io/modexo-ros2-docs/downloads/) [![GitHub Releases](https://img.shields.io/badge/GitHub%20Releases-24292f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ExoSystem-Project/modexo-ros2-docs/releases)
