# Blue-Mneme
## Long Title
Hand Gesture-Based Real-Time Audio Control System

## Short Title
Blue-Mneme

## Project Topic
A) Camera Topics

---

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

# Team Members and Roles

## Vaibhav Rana
**Role:**

**Contribution Justification:**  


## Zach Adams
**Role:**

**Contribution Justification:**  

---

# Deliverables and KPIs

## Deliverable 1 - Real-Time Gesture Detection
The system must reliably detect and classify at least 5 distinct hand gestures from live camera input.

**KPI:** &ge;85% gesture recognition accuracy accross all 5 gesture classes under normal indoor lighting conditions.

## Deliverable 2 - Low Latency Audio Control
Detected gestures must translate to audible audio changes with minimal perceptible delay.

**KPI:** End-to-end gesture-to-audio delay latency of <200ms measured from gesture onset to speaker output change. 

## Deliverable 3 - Reliable BLE Wireless Communication
The camera node must transmit gesture command packets to the base node over BLE without significant loss.

**KPI:** &ge;95% packet delivery success rate under standard indoor operating range (~5 metres).

## Deliverable 4 - Dashboard Visualisation
A web dashboard must display the current gesture state and real-time audio waveform (pre and post effect).

**KPI:** Dashboard data refreshes within 1 second of a gesture event, with waveform visualisation updating continuously.

## Deliverable 5 - Stable Zephyr RTOS Multitasking
The Zephyr RTOS firmware must manage concurrent tasks (BLE, audio, sensor) without crashes or deadlocks. 

**KPI:** System maintains stable operation for a minimum of 30 continuous minutes during a live demo scenario.

# System Architecture

## Block Diagram of the System

- **Insert here**

## Top Level Software Flow Chart

**Examples below**

**Camera Node**

<img width="199" height="813" alt="CameraNode drawio" src="https://github.com/user-attachments/assets/ee5081c0-0717-4ee5-bfb7-4578f7b08c6d" />

**Base Node**

<img width="169" height="713" alt="BaseNode drawio" src="https://github.com/user-attachments/assets/fe492c01-2457-4ee2-99df-33425511a043" />

## Message Protocol Diagram

**Diagram of BLE packet?**

---

# DIKW Pyramid Abstraction

## Data
- Raw camera image frames (15-25fps)
- Hand position coordinates
- Motion tracking data
- BLE packet transmission timestamps

## Information
- Classified gesture type
- DIrection and speed of movement
- Audio control commands derived from gestures
- Packet delivery statistics (success rate, latency)

## Knowledge
- Mapping gestures to musical/audio functions
- Identifying repeated user interaction patterns
- Understanding how gestures affect sound manipulation

## Wisdom
- Enables natural, expressive, and hardware-free musical interaction
- Demonstrates that embedded vision systems can replace traditional physical controls (knobs, buttons, sliders)
- Supports accessible and inclusive human-computer interaction for live performance
- Illustrates the broader potential for gesture-driven IoT interfaces in creative domains

---

# System Integration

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

---

# Wireless Network Communications

## Network Topology

The system uses a **star topology** with two nodes:

- **Camera Node** (peripheral): XIAO nRF52840 with camera — captures and classifies gestures, transmits commands over BLE NUS
- **Base Node** (central): XIAO nRF52840 — receives BLE NUS data, drives audio output and forwards data to the Python dashboard

## Protocol

**Bluetooth Low Energy (BLE) with Nordic UART Service (NUS)** is used for camera-node-to-base-node communication. NUS emulates a serial UART interface over BLE, providing a simple string/byte stream channel between nodes.

| Parameter | Value |
|---|---|
| Protocol | BLE 5.0 with NUS profile |
| Role | Peripheral (camera node) → Central (base node) |
| TX/RX Characteristics | NUS TX (notify), NUS RX (write) |
| Payload size | ~5–20 bytes per gesture packet (NUS frame) |
| Expected data rate | ~1–5 packets/second (event-driven on gesture change) |
| Range | ~5–10 metres indoor |

**Tago.io Dashboard** receives data from the base node via the Tago.io MQTT broker over Wi-Fi. The base node publishes gesture events and audio parameter values to Tago.io, which renders them on a cloud-hosted dashboard.

| Parameter | Value |
|---|---|
| Platform | Tago.io |
| Protocol | MQTT over Wi-Fi |
| Authentication | Tago.io device token |
| Data | Gesture ID + audio parameter values as JSON payload |
| Dashboard | Tago.io widgets (waveform display, gesture activity log) |

# Zephyr RTOS Advanced Libraries

| Library / Feature | Usage in Project |
|---|---|
| **Zephyr BLE stack (`zephyr/bluetooth.h`)** | Full BLE peripheral role implementation on the camera node — GATT service definition, connection management, and notification-based gesture packet transmission to the central base node |
| **Zephyr Kernel Threads (`k_thread`)** | Concurrent multithreading for camera capture, gesture classification, and BLE transmission tasks running as independent threads with defined stack sizes and priorities |
| **Zephyr Work Queues (`k_work`)** | Deferred processing of gesture classification results from ISR context into a work queue, decoupling time-critical BLE ISRs from heavier classification logic |
| **Zephyr Semaphores (`k_sem`)** | Synchronisation between the camera capture thread and the classification thread — ensures frames are not overwritten before processing is complete |
| **Zephyr PWM API (`zephyr/drivers/pwm.h`)** | PWM-based audio signal generation on the base node for speaker output, allowing software-controlled frequency and duty cycle manipulation for audio effects |
| **Zephyr SPI/I2C API** | Camera module interface for frame data transfer from the Arducam/ESP32-CAM to the nRF52840 |
| **Zephyr MQTT client (`zephyr/net/mqtt.h`)** | Used on the base node to publish gesture event and audio parameter data to the Tago.io MQTT broker over Wi-Fi, enabling real-time cloud dashboard updates |

---

# Equipment

| Item | Quantity | Purpose |
|---|---|---|
| Seeed Studio XIAO nRF52840 | 2 | Camera node MCU and base node MCU |
| Arducam Mini or ESP32-CAM | 1 | Image capture for gesture detection |
| Speaker / audio output module | 1 | Audio actuator at base node |
| USB cables | 2 | Power and programming |
| Breadboard and jumper wires | 2 sets | Prototyping connections |
| PC (development host) | 1 | Dashboard hosting, MediaPipe pipeline (if offloaded) |


# Task Allocation Timeline
- **Insert gantt chart**
- Assign tasks to us

