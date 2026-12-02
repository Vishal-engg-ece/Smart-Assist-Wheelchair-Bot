Smart Assist Wheelchair-Bot

IoT-Based Obstacle Detection & Mobility System

"Project" (docs/images/project-banner.png)

An ESP32-based intelligent wheelchair prototype integrating Bluetooth directional control, voice-command mobility, ultrasonic obstacle detection and MPU6050-based tilt monitoring with priority-based safety mechanisms.

Conference: 7th International Conference on IoT Based Control Networks and Intelligent Systems (ICICNIS 2026)

---

 1. Project Overview

The Smart Assist Wheelchair-Bot is an embedded assistive mobility prototype developed to improve wheelchair safety and accessibility.

The system uses an ESP32 microcontroller as its central processing unit. It receives directional commands through a Bluetooth-enabled mobile interface and monitors environmental and inclination conditions using sensors.

A priority-based safety mechanism allows detected hazardous conditions to override normal movement commands and stop the motors.

 2. Problem Statement

Conventional wheelchair systems may lack integrated obstacle detection, tilt monitoring and multiple accessible control interfaces.

This project aims to develop a compact and affordable embedded mobility prototype that combines wireless control with fundamental safety-monitoring functions.

 3. Key Features

- Bluetooth-based directional control.
- Voice-command mobility control through a mobile interface.
- Real-time ultrasonic obstacle detection.
- MPU6050-based tilt monitoring.
- Priority-based automatic safety stopping.
- ESP32-based embedded processing.
- BTS7960 motor control.
- LED/alert indication for safety conditions.

 4. System Architecture

The system is organized into six functional modules:

1. Input Control – Bluetooth and voice commands.
2. Processing Unit – ESP32 microcontroller.
3. Sensor Monitoring – Ultrasonic and MPU6050 sensors.
4. Motor Control – BTS7960 motor driver.
5. Safety Mechanism – Priority-based safety logic.
6. Output Stage – DC motors and alert indication.

"System Architecture" (docs/images/system-architecture.png)

Figure: Functional architecture of the proposed intelligent wheelchair system.

 5. Hardware Components

Component| Function
ESP32| Main controller
Ultrasonic Sensor| Forward obstacle detection
MPU6050| Tilt monitoring
BTS7960| DC motor driver
DC Motors| Wheelchair movement
Mobile Application| Bluetooth and voice control
LED/Alert Circuit| Safety indication
Force-Sensitive Sensor| User-presence input

Note: The paper reports implementation of the force-sensitive sensor but does not include quantitative validation of its performance.

 6. Working Methodology

1. The user provides directional commands through a mobile application.
2. Commands are transmitted to the ESP32 through Bluetooth.
3. The ESP32 processes the received commands.
4. The ultrasonic sensor continuously monitors forward obstacles.
5. The MPU6050 monitors the wheelchair's inclination.
6. The safety logic evaluates sensor conditions.
7. The BTS7960 controls the DC motors according to the processed commands.
8. When a predefined hazardous condition is detected, the safety mechanism overrides normal movement and stops the motors.

 7. Experimental Results

The prototype was evaluated under controlled indoor conditions.

A. Ultrasonic Ranging Accuracy

Parameter| Result
Reference distances| 10–100 cm
Total measurements| 40
Mean Absolute Error (MAE)| 0.273 cm
Root Mean Square Error (RMSE)| 0.319 cm
Mean percentage error| 0.796%

B. Functional Performance

Function| Trials| Successful| Success Rate
Obstacle detection| 40| 39| 97.5%
Bluetooth control| 50| 50| 100%
Voice control| 50| 50| 100%
Automatic safety stop| 10| 10| 100%

C. Tilt Monitoring

- Tested inclination angles: 0°–30°.
- Measurement interval: 5°.
- Five measurements per angle.
- Safety alarm inactive up to 15°.
- Safety alarm activated from 20° onward.

D. ESP32 Command-Processing Latency

- Number of trials: 100.
- Minimum processing interval: 11 μs.
- Maximum processing interval: 15 μs.

Important: This represents ESP32-side command-processing latency, not complete end-to-end Bluetooth communication latency.

E. Automatic Safety Stop

- Forward-motion trials: 10.
- Successful stops: 10.
- Success rate: 100%.
- Approximate observed stopping offset: 30.48 cm.

The stopping offset is an approximate prototype observation, not a separately validated stopping-distance measurement.

 8. Prototype Implementation

"Hardware Prototype" (docs/images/hardware-prototype.png)

The prototype was developed using a compact four-wheel chassis driven by DC motors.

The ESP32 acts as the central controller, interfacing with the sensor modules, wireless communication interface, alert circuitry and BTS7960 motor-driver stage.

 9. Mobile Application Interface

"Mobile Application" (docs/images/mobile-application.png)

The mobile interface supports Bluetooth directional commands and voice-based mobility control.

 10. Repository Structure

Smart-Assist-Wheelchair-Bot/
│
├── docs/
│   ├── images/
│   │   ├── project-banner.png
│   │   ├── system-architecture.png
│   │   ├── hardware-prototype.png
│   │   └── mobile-application.png
│   │
│   ├── IEEE_Research_Paper.pdf
│   └── Project_Presentation.pdf
│
├── firmware/
│   └── main.ino
│
├── hardware/
│   └── components.md
│
├── results/
│   └── experimental-results.md
│
└── README.md

Add the firmware, presentation and research paper only when you have the corresponding files and permission to distribute them.

 11. Limitations & Future Enhancements

- Outdoor environment testing.
- Extended ultrasonic obstacle-detection evaluation.
- End-to-end Bluetooth latency measurement.
- Battery endurance and power-consumption analysis.
- Long-term reliability testing.
- Quantitative user-presence sensor validation.
- Real-world mobility evaluation.
- Improved security and scalability.

The current prototype does not implement fully autonomous navigation or path planning.

 12. Research Publication

Paper Title: Smart Assist Wheelchair-Bot: IoT-Based Obstacle Detection & Mobility System

Conference: Proceedings of the 7th International Conference on IoT Based Control Networks and Intelligent Systems (ICICNIS-2026).

ISBN: 979-8-3195-0523-1

Publication: IEEE Conference Proceedings, 2026.

 13. Project Team

- Mr. Karthik S – Project Mentor / Co-author
- Vishal N – Student Researcher
- Jeeva S – Student Researcher
- Sithickraj S – Student Researcher

Department: Electronics and Communication Engineering

Institution: KIT – Kalaignarkarunanidhi Institute of Technology, Coimbatore, Tamil Nadu, India.

 Acknowledgement

We sincerely thank our project mentor, department faculty members and institution for their guidance and support throughout the development and experimental evaluation of this project.

---

This repository documents the prototype implementation and research work. The reported experimental results are limited to the conditions described in the research paper.

If you find this project interesting, explore the repository and its implementation.
