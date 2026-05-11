# Blue-Mneme

## Long Title
Camera-Based Smart Waste Classification and Sorting System

## Short Title
Blue-Mneme

## Project Topic
A) Camera Topics

## Project Overview

Blue-Mneme is a smart embedded gesture recognition system that uses a camera module to detect hand gestures and manipulate audio output in real time, inspired by the gesture-controlled performance style used by Imogen Heap and the Mi.Mu gloves project.

The system uses a camera module such as an ESP32-CAM or Arducam connected to a Seeed Studio XIAO nRF52840 platform running Zephyr RTOS. Hand gestures are captured and processed using lightweight image-processing or machine-learning algorithms. Detected gestures are mapped to audio effects such as:
- Volume adjustment
- Pitch shifting
- Filter modulation
- Playback control
- Audio distortion/reverb effects

The processed gesture data is transmitted wirelessly to a base node or audio-processing node, which applies the audio modifications through a speaker or connected audio system. A dashboard visualises gesture activity and audio parameter changes in real time.

The motivation for this project is to explore embedded real-time vision systems, wireless communication, and human-computer interaction through expressive gesture-based audio control.

---

# 1. Team Members and Roles

## Vaibhav Rana
**Role:**

**Contribution Justification:**  


## Zach Adams
**Role:**

**Contribution Justification:**  

# 2. Deliverables and KPIs
## Deliverable 1 - Real Time Gesture Detection
**KPI**
- >=85% Gesture recognition accuracy
## Deliverable 2 - Low Latency Audio Control
**KPI**
- <200ms Response delay
## Deliverable 3 - Wireless Communication
**KPI**
- >=95% Packet success rate
## Deliverable 4 - Dashboard Visualisation
**KPI**
- Updates within 1 second
## Deliverable 5 - Stable Zephyr RTOS Multitasking
**KPI**
- 30+ minutes stable runtime

# 3. Diagrams
## Block Diagram of the System
## Flow Chart of Software Implementation
## Message Protocol Diagram

# 4. DIKW Pyramid Abstraction
## Data
- Raw camera image frames
- Hand position coordinates
- Motion tracking data
- Gesture timing information
## Information
- Classified gesture type
- DIrection and speed of movement
- Audio control commands generated from gestures
## Knowledge
- Mapping gestures to musical/audio functions
- Identifying repeated user interaction patterns
- Understanding how gestures affect sound manipulation
## Wisdom
- Enables natural and expressive musical interaction
- Demonstrates how embedded vision systems can replace traditional hardware controls
- Encourages intuitive performance based human computer interaction

# 5. System Integration

# 6. Wireless Network Communications

# 7. Zephyr RTOS Advanced Libraries

# 8. Task Allocation Timeline

