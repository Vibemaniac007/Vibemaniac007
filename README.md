<div align="center">

# Hi, I'm Anand Illiveettil Suresh 👋

### Controls, Automation & Robotics Systems Engineer

M.Sc. Autonomy Technologies student at  
**Friedrich-Alexander-Universität Erlangen-Nürnberg**

[![Portfolio](https://img.shields.io/badge/Portfolio-View%20Website-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://anandilliveettilsureshh.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anandislinked)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anand.illiveettil.suresh@gmail.com)

![Location](https://img.shields.io/badge/Location-Erlangen%2C%20Germany-555555?style=flat-square)
![Internship](https://img.shields.io/badge/Mandatory%20Internship-Available%20Immediately-success?style=flat-square)
![German](https://img.shields.io/badge/German-A2%20%7C%20B1%20in%20progress-555555?style=flat-square)

</div>

---

## About Me

I am an M.Sc. student in **Autonomy Technologies** at FAU Erlangen-Nürnberg, specialising in **Human-System Interfaces** and **Planning & Control**.

Before beginning my master's degree, I worked for two years as an **Instrumentation and Control Engineer**, contributing to industrial projects in LPG processing, power generation, polymer production and paper-mill automation.

My work combines:

- Control-system design and simulation
- Industrial automation and commissioning
- Robotics and autonomous systems
- Machine learning and computer vision
- System integration, testing and validation

I am currently seeking a **mandatory internship** in control engineering, automation, robotics, systems engineering, simulation, or test and validation.

---

## 🏆 Hackathons

**Best Technical Solution, [Healthcare Hackathon Bavaria 2026](https://www.bayern-innovativ.de/en/events-dates/health/detail/healthcare-hackathon-bavaria-hack-until-the-doctor-comes-november/)**, hosted by **Microsoft** (host and technical partner) in Munich. Our team won with [PraxisPulse](https://github.com/Vibemaniac007/hackathon-portfolio), a crisis-communication app and live dashboard for medical practices.

My part was the complete backend and frontend development:

- **API and backend:** Contract-first REST API (OpenAPI, code generation) in Java 21 and Quarkus, with Hibernate Panache on H2 for development and a PostgreSQL production profile.
- **Messaging and status:** Endpoints for surveys, information messages, answers, disruption reports, notes and a per-practice activity timeline.
- **Sign-in:** PBKDF2-SHA256 password hashing, bearer tokens stored only as hashes, and account blocking that revokes devices.
- **Crisis map:** MapLibre GL map with clustering and heat layers, radius-based incident targeting and a 1 km watch zone.
- **Dashboard and apps:** Vanilla JavaScript dashboard with district and specialty statistics, German/English and dark mode, plus the practice app in Flutter and as a web app.

<p>
  <img src="https://raw.githubusercontent.com/Vibemaniac007/hackathon-portfolio/main/docs/photos/team-award.jpg" alt="The winning team with the award" width="49%">
  <img src="https://raw.githubusercontent.com/Vibemaniac007/hackathon-portfolio/main/docs/screenshots/overview.jpg" alt="PraxisPulse dashboard" width="49%">
</p>

**Also took part:** [Siemens Healthineers Robotics and AI Hackathon 2026](https://innovation.siemens-healthineers.com/shift/robotics-and-ai-hackathon-2026/overview) (Erlangen, 22–24 October 2026), where our team built a [robot patient companion](https://github.com/Vibemaniac007/hackathon-portfolio/tree/main/patient-companion) for CT examinations. My part was backend and frontend development:

- **Console server:** Dependency-light Python HTTP server with threaded camera workers, MJPEG video streams, a JSON state API and key-protected HTTPS access on the local network.
- **Escort logic:** State machine covering consent, identification, staff confirm or reject (three attempts), guiding, patient-lost alarm and help requests.
- **Perception:** On-device face detection (YuNet) and recognition (SFace) with OpenCV, using a cosine threshold plus a top-two margin, and frame-by-frame target following.
- **Screens:** Staff console and patient screen in plain JavaScript, with browser camera capture and spoken prompts.
- **Privacy and limits:** Face templates stay in memory and are deleted at trip end. Robot motion and the gateway are simulated.

## Public Repositories

| Repository | What it is |
|---|---|
| [hackathon-portfolio](https://github.com/Vibemaniac007/hackathon-portfolio) | Two healthcare hackathon prototypes: crisis dashboard and robot patient companion |
| [maglev-mpc-simulink](https://github.com/Vibemaniac007/maglev-mpc-simulink) | Model predictive control of magnetic levitation |
| [fdms-system](https://github.com/Vibemaniac007/fdms-system) | Reconstruction of our face-mask detection and sanitisation project |
| [ai-job-application-assistant](https://github.com/Vibemaniac007/ai-job-application-assistant) | Template for AI-assisted job applications |
| [hgs-seminar-documents](https://github.com/Vibemaniac007/hgs-seminar-documents) | Seminar presentation and report on predictive gait simulation |

---

## Current Focus

### Master's Thesis

**Cross-Modal Knowledge Distillation for Bottle Fall Detection**

Developing an audio-based bottle-fall detection system using knowledge transferred from a video-based teacher model.

Current work includes:

- Building an end-to-end Python data-processing pipeline
- Extracting and validating synchronised audio and video data
- Creating audio windows and mel spectrograms
- Implementing PyTorch datasets and DataLoaders
- Creating experiment-level training, validation and test splits
- Developing CNN-based training and evaluation pipelines
- Investigating video-derived pseudo-labels
- Developing cross-modal teacher-student knowledge distillation

**Technologies:** Python, PyTorch, OpenCV, audio processing, computer vision, CNNs, knowledge distillation

---

## Professional Experience

### Instrumentation and Control Engineer  
**Oryx Instrumentation | Kochi, India | 2021–2023**

- Delivered instrumentation and control projects across LPG processing, power generation, polymer production and paper-mill automation.
- Supported commissioning of boiler and turbine instrumentation for a **7 MW captive power plant**.
- Worked on PLC-based precision feeder systems for a polymer production facility.
- Supervised control-panel installation, cable routing, termination and field commissioning.
- Performed calibration and functional testing of sensors and field instruments.
- Supported pneumatic and hydraulic instrumentation activities.
- Integrated and tested PLC-, HMI-, SCADA- and DCS-based systems.
- Diagnosed wiring, signal and control-system faults during commissioning.
- Coordinated with clients, suppliers, subcontractors and multidisciplinary engineering teams.
- Prepared commissioning reports, quality records and system handover documentation.

---

## Selected Projects

### Advanced Control of a Magnetic Levitation System

- Developed and tuned an MPC-based controller using MATLAB/Simulink.
- Built a Software-in-the-Loop simulation environment.
- Evaluated system stability, reference tracking and controller performance.
- Investigated control strategies for nonlinear magnetic levitation dynamics.

**Technologies:** MATLAB, Simulink, MPC, SiL, control-system modelling

---

### Active Suspension Control System

- Modelled an active suspension system.
- Designed LQR and eigenvalue-placement controllers.
- Analysed system stability and closed-loop performance.
- Evaluated controller behaviour through simulation.

**Technologies:** MATLAB, Simulink, LQR, state-space control

---

### Two-Tank Process Control

- Developed PI, feedforward and anti-windup control strategies.
- Implemented model-matching techniques for dynamic systems.
- Evaluated reference tracking and disturbance rejection.
- Conducted simulation and validation activities.

**Technologies:** PI control, feedforward control, anti-windup, model matching

---

### Computer Vision-Based Safety Monitoring System

- Developed a face-mask detection and sanitation system in a team of three.
- Integrated body-temperature sensing and occupancy monitoring.
- Applied computer vision to improve compliance with workplace safety requirements.
- Connected sensing, detection and user-interface components into a complete prototype.

**Technologies:** TensorFlow, computer vision, Android Studio, Firebase, sensors

---

### Automated Shopping Cart

- Designed a smart shopping-cart prototype with automatic billing.
- Integrated a product-information display and RFID-based anti-theft functionality.
- Developed the embedded control and sensing concept using Arduino.

**Technologies:** Arduino, RFID, embedded systems, sensors

---

### Hydraulic Robotic Arm

- Designed and constructed a small-scale hydraulic robotic-arm prototype.
- Demonstrated mechanical movement using syringe-based hydraulic actuation.
- Explored basic mechanical prototyping and actuator coordination.

**Areas:** Robotics, mechanical prototyping, hydraulic actuation

---

## Technical Skills

### Control and Automation

![MPC](https://img.shields.io/badge/MPC-Control-555555?style=flat-square)
![LQR](https://img.shields.io/badge/LQR-Control-555555?style=flat-square)
![PID](https://img.shields.io/badge/PI%20%2F%20PID-Control-555555?style=flat-square)
![PLC](https://img.shields.io/badge/PLC-Automation-555555?style=flat-square)
![SCADA](https://img.shields.io/badge/SCADA-Automation-555555?style=flat-square)
![DCS](https://img.shields.io/badge/DCS-Automation-555555?style=flat-square)

`MPC` · `LQR` · `PI/PID` · `State-Space Control` · `Eigenvalue Placement` · `Model Matching` · `Feedforward Control` · `Anti-Windup` · `PLC` · `HMI` · `SCADA` · `DCS` · `System Integration` · `Commissioning`

### Programming and Robotics

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)
![ROS2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

`Python` · `C++` · `MATLAB/Simulink` · `ROS 2` · `Linux` · `Git` · `LaTeX`

### AI and Perception

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

`PyTorch` · `TensorFlow` · `OpenCV` · `Computer Vision` · `CNNs` · `Audio Processing` · `Mel Spectrograms` · `Knowledge Distillation`

### Testing and Engineering

`Software-in-the-Loop` · `Hardware-in-the-Loop` · `Functional Testing` · `Calibration` · `Fault Diagnosis` · `Technical Troubleshooting` · `Technical Documentation`

---

## Education

### M.Sc. Autonomy Technologies  
**Friedrich-Alexander-Universität Erlangen-Nürnberg**  
2023–Present

Specialisation:

- Human-System Interfaces
- Planning and Control

Master's thesis:

**Cross-Modal Knowledge Distillation for Bottle Fall Detection**

---

### B.Tech. Instrumentation and Control Engineering  
**SNM Institute of Management and Technology**  
2017–2021

Bachelor's thesis:

**Computer Vision-Based Safety Monitoring System**

---

## Certifications

- Postgraduate Diploma in Industrial Automation
- Distributed Control Systems
- Embedded Programming and PCB Design
- Automobile Prototyping Training
- C++ Programming

---

## Languages

- **English:** Fluent
- **German:** A2 completed, B1 in progress
- **Malayalam:** Native

---

## Areas of Interest

- Intelligent control systems
- Industrial automation
- Autonomous systems
- Robotics
- Machine learning for physical systems
- Computer vision
- Human-centred technology
- Digital innovation

---

## Let's Connect

I am open to opportunities and technical discussions in:

**Control Engineering · Industrial Automation · Robotics · Autonomous Systems · Simulation · Test and Validation**

- Portfolio: [anandilliveettilsureshh.netlify.app](https://anandilliveettilsureshh.netlify.app/)
- LinkedIn: [linkedin.com/in/anandislinked](https://www.linkedin.com/in/anandislinked)
- Email: [anand.illiveettil.suresh@gmail.com](mailto:anand.illiveettil.suresh@gmail.com)

---

<div align="center">

### Engineering intelligent systems from sensing and control to autonomy.

</div>
