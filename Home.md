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

# 3. System Architecture
## Block Diagram of the System
## Top Level Software Flow Chart
**Examples below**
**Camera Node**
- Start → Initialise Camera → Capture Frame → Run Landmark Detection
→ Extract Keypoints → Classify Gesture → Package BLE Packet
→ Transmit via BLE → Wait for next frame → [Loop]
**Camera Node**
- Start → Initialise BLE → Listen for Packets → Receive Gesture Command
→ Map to Audio Effect → Apply Effect to Audio Stream
→ Push Update to Dashboard → [Loop]
## Message Protocol Diagram
**Diagram of BLE packet?**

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
## Camera / Vision Sensor

**Sensor:** ESP32-CAM or Arducam connected to XIAO nRF52840 via SPI/I2C  
**Data Type:** RGB image frames at 15–30 fps, scaled to 320×240 for processing efficiency  
**Integration:** The camera module captures frames continuously. Frames are passed to the MediaPipe Hands landmark pipeline, which outputs 21 (x, y) keypoint coordinates. A rule-based classifier then maps keypoint geometry (e.g. finger extension ratios, wrist angle) to one of 5 gesture classes. Classification runs on a companion processor (ESP32 or PC-side) due to compute constraints of the nRF52840.

## Audio Actuator

**Actuator:** Speaker connected to base node via PWM audio or USB audio interface  
**Data Type:** Audio effect control commands (gesture ID + parameter value) received over BLE  
**Integration:** The base node receives BLE packets from the camera node, decodes the gesture command, and applies the corresponding audio effect to the active audio stream using a software audio processing library. Effects include volume scaling, pitch shifting (via FFT), and filter modulation.

## Web Dashboard

**Interface:** Browser-based dashboard served locally (Node.js or Python Flask)  
**Data:** Receives gesture events and audio parameter values via WebSocket or MQTT  
**Integration:** The base node publishes gesture events and audio state to a local MQTT broker. The dashboard subscribes to these topics and renders: current gesture label, real-time audio waveform (pre- and post-effect), and historical gesture activity.

# 6. Wireless Network Communications

## Network Topology

The system uses a **star topology** with two nodes:

- **Camera Node** (peripheral): XIAO nRF52840 with camera — captures and classifies gestures, transmits commands
- **Base Node** (central): XIAO nRF52840 or PC — receives BLE packets, drives audio and dashboard

## Protocol

**Bluetooth Low Energy (BLE)** is used for camera-node-to-base-node communication.

# 7. Zephyr RTOS Advanced Libraries

# 8. Equipment

| Item | Quantity | Purpose |
|---|---|---|
| Seeed Studio XIAO nRF52840 | 2 | Camera node MCU and base node MCU |
| Arducam Mini or ESP32-CAM | 1 | Image capture for gesture detection |
| Speaker / audio output module | 1 | Audio actuator at base node |
| USB cables | 2 | Power and programming |
| Breadboard and jumper wires | 1 set | Prototyping connections |
| PC (development host) | 1 | Dashboard hosting, MediaPipe pipeline (if offloaded) |


# 9. Task Allocation Timeline

