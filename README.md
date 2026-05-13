# ABB Robot and Siemens PLC Based Material Handling Automation Cell

## Industrial Automation Portfolio Project

This project demonstrates a complete industrial automation material handling cell integrating:

- ABB RobotStudio
- Siemens S7-1200 PLC
- Factory I/O
- Siemens KTP400 HMI
- PROFINET Industrial Communication
- PLC-Robot Handshake Logic
- Conveyor Material Handling Automation
- Pick-and-Place Robotic Sequencing

The project simulates a real industrial production environment where a conveyor transports boxes to a robotic pickup station. A Siemens PLC controls conveyor movement, communicates with the ABB robot, manages sequence logic, monitors alarms, and provides operator interaction through HMI visualization.

---

# System Architecture

![Architecture](images/architecture.png)

---

# Project Objectives

The primary objective of this project is to develop a realistic industrial automation cell demonstrating:

- PLC-based conveyor automation
- Industrial robotic integration
- Real-time sensor feedback
- PLC-Robot handshake communication
- HMI monitoring and control
- Alarm handling and diagnostics
- Automated pick-and-place operation
- Industrial sequence control

---

# System Workflow

1. Conveyor starts moving
2. Box travels toward pickup station
3. Photoelectric sensor detects box
4. PLC stops conveyor motor
5. PLC generates pick request signal
6. PLC sends robot start command
7. ABB robot performs pick-and-place cycle
8. Robot places box in output zone
9. Robot sends cycle complete signal
10. PLC restarts conveyor
11. Continuous automatic operation repeats

---

# Hardware and Software Used

| Component | Description |
|---|---|
| Siemens S7-1200 PLC | Main automation controller |
| Siemens KTP400 HMI | Operator control panel |
| ABB IRB 120 / IRB 140 | Industrial robot |
| Factory I/O | Industrial simulation environment |
| RobotStudio | ABB robot simulation software |
| TIA Portal | Siemens PLC engineering software |
| PROFINET | Industrial Ethernet communication |

---

# Industrial Features Implemented

## Conveyor Automation

- Automatic conveyor control
- Sensor-triggered stopping logic
- Automatic restart sequencing

## PLC-Robot Handshake

- Robot start request
- Robot busy monitoring
- Robot cycle complete acknowledgement

## HMI Monitoring

- Start/Stop controls
- Auto/Manual selection
- Alarm reset
- System status indicators

## Alarm Handling

- Robot timeout detection
- Conveyor fault indication
- Alarm lamp activation
- TON timer supervision

## Industrial Sequencing

- Sequential operation logic
- Interlock conditions
- Automated production cycle

---

# PLC I/O Mapping

| Tag Name | Address | Type | Description |
|---|---|---|---|
| START_PB | I0.0 | Bool | System Start Pushbutton |
| STOP_PB | I0.1 | Bool | System Stop Pushbutton |
| BOX_SENSOR | I0.2 | Bool | Box Detection Sensor |
| AUTO_MODE | I0.3 | Bool | Automatic Mode Selector |
| ROBOT_BUSY | I0.4 | Bool | Robot Busy Feedback |
| ROBOT_DONE | I0.5 | Bool | Robot Cycle Complete |
| CONVEYOR_MOTOR | Q0.0 | Bool | Conveyor Motor Output |
| ROBOT_START | Q0.1 | Bool | Robot Start Command |
| ALARM_LAMP | Q0.2 | Bool | Alarm Indicator Lamp |
| SYSTEM_RUN | M0.0 | Bool | Internal Run Bit |
| PICK_REQUEST | M0.1 | Bool | Robot Pick Request |
| PICK_COMPLETE | M0.2 | Bool | Pick Completion Bit |

---

# PLC Sequence Logic

## Network 1 — Start Stop Latch

Maintains system run condition using seal-in logic.

## Network 2 — Conveyor Control

Conveyor runs only when:

- System is running
- Auto mode is active
- No box detected at pickup station

## Network 3 — Pick Request Generation

Box sensor detection triggers robot pickup request.

## Network 4 — Robot Start Command

PLC sends start command when robot is available.

## Network 5 — Pick Request Reset

Robot done signal resets pickup request.

## Network 6 — Alarm Timer Logic

TON timer activates alarm if robot remains busy for more than 10 seconds.

---

# Structured Text Logic

```pascal
IF START_PB THEN
    SYSTEM_RUN := TRUE;
END_IF;

IF STOP_PB THEN
    SYSTEM_RUN := FALSE;
END_IF;

IF SYSTEM_RUN AND AUTO_MODE AND NOT BOX_SENSOR THEN
    CONVEYOR_MOTOR := TRUE;
ELSE
    CONVEYOR_MOTOR := FALSE;
END_IF;

IF BOX_SENSOR THEN
    PICK_REQUEST := TRUE;
END_IF;

IF PICK_REQUEST AND NOT ROBOT_BUSY THEN
    ROBOT_START := TRUE;
END_IF;

IF ROBOT_DONE THEN
    PICK_REQUEST := FALSE;
    ROBOT_START := FALSE;
END_IF;
```

---

# ABB Robot Logic

Robot simulation is developed in ABB RobotStudio using RAPID programming language.

## Robot Targets

- HomePos
- PickPos
- PlacePos

## Robot Functions

- Wait for PLC pickup request
- Set robot busy signal
- Move to pickup location
- Pick simulated object
- Move to placement location
- Place object
- Return home
- Send cycle complete signal

---

# PLC-Robot Handshake Signals

| PLC Signal | Robot Signal | Function |
|---|---|---|
| ROBOT_START | DI_1 | Robot Start Command |
| ROBOT_BUSY | DO_BUSY | Robot Busy Feedback |
| ROBOT_DONE | DO_DONE | Robot Cycle Complete |

---

# Factory I/O Layout

![Factory IO](images/factoryio_layout.png)

## Factory I/O Components

- Roller Conveyor
- Photoelectric Sensor
- Conveyor Motor
- Box Source
- Robot Pickup Area
- Output Drain

---

# HMI Features

![HMI](images/hmi_screen.png)

## HMI Controls

- Start Button
- Stop Button
- Auto Mode
- Manual Mode
- Alarm Reset

## HMI Indicators

- Conveyor Running
- Robot Busy
- Alarm Active
- Box Detected

## HMI Status Messages

- SYSTEM READY
- ROBOT WORKING
- CONVEYOR RUNNING
- FAULT ACTIVE

---

# RobotStudio Simulation

![RobotStudio](images/robotstudio.png)

The ABB robotic simulation demonstrates industrial pick-and-place automation integrated with Siemens PLC control logic.

---

# Ladder Logic

![Ladder Logic](images/ladder_logic.png)

TIA Portal ladder logic controls:

- Conveyor automation
- Robot handshake
- Pick request sequencing
- Alarm management
- Auto mode operation

---

# Sequence Diagram

![Sequence Diagram](images/sequence_diagram.png)

The sequence diagram illustrates communication between:

- Siemens PLC
- ABB Robot
- Conveyor System
- Sensors
- HMI

---

# Repository Structure

```text
abb-plc-material-handling-cell/
│
├── README.md
├── images/
├── videos/
├── plc_logic/
├── robotstudio/
├── hmi/
└── docs/
```

---

# Engineering Skills Demonstrated

- Industrial Automation
- PLC Programming
- Siemens TIA Portal
- ABB RobotStudio
- RAPID Programming
- Industrial Networking
- PROFINET Communication
- HMI Development
- Sequence Control
- Robotics Integration
- Conveyor Automation
- Sensor Integration
- Industrial Diagnostics

---

# Applications

This project reflects realistic industrial automation applications used in:

- Automotive Manufacturing
- Warehouse Automation
- Packaging Systems
- Material Handling Systems
- Smart Manufacturing
- Industry 4.0 Production Lines

---

# Author

Industrial Automation and Robotics Engineering Portfolio Project

Developed for professional GitHub engineering portfolio demonstration.

---