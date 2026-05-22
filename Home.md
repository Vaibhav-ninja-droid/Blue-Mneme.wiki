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

The system uses a camera module such as an ESP32-CAM or Arducam connected to a Seeed Studio XIAO nRF52840 platform running Zephyr RTOS. Hand gestures are captured and processed using lightweight image-processing or machine-learning algorithms. 

Detected gestures are mapped to audio effects such as:
- Volume adjustment
- Pitch shifting
- Filter modulation
- Playback control
- Audio distortion/reverb effects

Gesture command packets are transmitted wirelessly via BLE NUS from the camera node to the base node, which applies audio modifications through a connected speaker. Gesture and audio state data is forwarded from the base node to a PC over USB serial, where a Python bridge publishes it to Tago.io via MQTT for real-time cloud dashboard visualisation.

The motivation for this project is to explore embedded real-time vision systems, BLE wireless communication, and human-computer interaction through expressive gesture-based audio control.


---

# Team Members and Roles

## Vaibhav Rana
I am responsible for the Zephyr RTOS firmware development across both nodes, including BLE NUS configuration, inter-node communication, and audio output control via PWM. I will manage the low-level hardware integration between the camera module and the nRF52840, and ensure reliable packet delivery between the camera node and base node.


## Zach Adams
I am responsible for the computer vision pipeline on the camera node, including image capture, gesture feature extraction, and rule-based gesture classification. I will also develop and configure the Tago.io dashboard and the Python bridge that forwards gesture and audio data from the base node to the cloud.
 

---

# Deliverables and KPIs

## Deliverable 1 - Real-Time Gesture Detection
The system must reliably detect and classify at least 5 distinct hand gestures from live camera input.

**KPI:** &ge;85% gesture recognition accuracy across all 5 gesture classes under normal indoor lighting conditions.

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

```mermaid
flowchart LR
    A[Hand Gesture] --> B[Camera Module<br>ESP32-CAM / Arducam]
    B --> C[Camera Node<br>XIAO nRF52840 + Zephyr RTOS]
    C --> D[Gesture Detection / Classification]
    D --> E[BLE NUS Gesture Packet]
    E --> F[Base Node<br>XIAO nRF52840 + Zephyr RTOS]
    F --> G[Audio Control Logic]
    G --> H[Speaker / Audio Output]
    F --> I[USB Serial / MQTT Bridge]
    I --> J[Tago.io / Web Dashboard]
```

## Top Level Software Flow Chart

**Camera Node**

<img width="199" height="813" alt="CameraNode drawio" src="https://github.com/user-attachments/assets/ee5081c0-0717-4ee5-bfb7-4578f7b08c6d" />

**Base Node**

<img width="169" height="713" alt="BaseNode drawio" src="https://github.com/user-attachments/assets/fe492c01-2457-4ee2-99df-33425511a043" />

## Message Protocol Diagram

The camera node sends compact gesture command packets to the base node using BLE NUS. Each packet represents the most recent recognised gesture and the control value associated with it.

```mermaid
sequenceDiagram
    participant C as Camera Node
    participant B as Base Node
    participant P as PC Bridge
    participant D as Dashboard

    C->>C: Capture camera frame
    C->>C: Detect and classify gesture
    C->>B: BLE NUS packet: gesture_id, value, timestamp
    B->>B: Decode gesture packet
    B->>B: Apply audio effect
    B->>P: Send gesture/audio state over USB serial
    P->>D: Publish data to dashboard via MQTT
```

### BLE Gesture Packet Format

| Field | Size | Example | Description |
|---|---:|---|---|
| Start byte | 1 byte | `0xAA` | Marks the beginning of a packet |
| Gesture ID | 1 byte | `0x02` | Identifies the recognised gesture |
| Parameter value | 1 byte | `75` | Audio control value, such as volume percentage |
| Timestamp | 4 bytes | `123456` | Time of the gesture event in milliseconds |
| Checksum | 1 byte | `0x5C` | Simple error detection value |

### Example Gesture IDs

| Gesture ID | Gesture | Audio Action |
|---:|---|---|
| `0x01` | Open palm | Play / enable audio |
| `0x02` | Closed fist | Stop / mute audio |
| `0x03` | Swipe up | Increase volume |
| `0x04` | Swipe down | Decrease volume |
| `0x05` | Pinch | Apply pitch/filter effect |
Frequency up
Frequency down
Reset filters
x amount of preloaded sounds

---

# DIKW Pyramid Abstraction

## Data
- Raw camera image frames (15-25fps)
- Hand position coordinates
- Motion tracking data
- BLE packet transmission timestamps

## Information
- Classified gesture type
- Direction and speed of movement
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
**Data Type:** RGB image frames at 15–25 fps
**Integration:** The camera module captures frames continuously and passes them to the XIAO nRF52840 camera node for on-device processing. The camera node runs a lightweight computer vision pipeline that extracts key geometric features from each frame, such as finger positions, extension ratios, and hand shape. A rule-based classifier maps these features to one of 5 gesture classes. The resulting gesture command is packaged into a BLE NUS packet and transmitted to the base node, which applies the corresponding audio effect.

## Audio Actuator

**Actuator:** Speaker connected to base node via PWM audio or USB audio interface  
**Data Type:** Audio effect control commands (gesture ID + parameter value) received over BLE  
**Integration:** The base node receives BLE packets from the camera node, decodes the gesture command, and applies the corresponding audio effect to the active audio stream using a software audio processing library. Effects include volume scaling, pitch shifting (via FFT), and filter modulation.

## Web Dashboard

**Interface:** Tago.io cloud dashboard  
**Data:** Receives gesture events and audio parameter values via MQTT, published by a Python bridge running on a PC  
**Integration:** The base node forwards gesture and audio state data to the PC over USB serial. A Python script on the PC reads this data and publishes it to the Tago.io MQTT broker over Wi-Fi. The Tago.io dashboard renders the current gesture label, audio parameter values, and historical gesture activity using Tago.io widgets.

---
# Algorithms Used

## Gesture Recognition Algorithm

The system uses a lightweight hand-gesture recognition pipeline. Camera frames are captured and reduced in resolution to lower processing cost. Hand landmarks are extracted using a hand-tracking pipeline such as MediaPipe Hands, which produces 21 hand keypoint coordinates. These keypoints are then processed using a rule-based classifier.

The classifier checks features such as:

- Number of extended fingers
- Distance between fingertips and palm/wrist
- Hand movement direction
- Relative position of thumb and index finger
- Change in gesture state over time

Each recognised gesture is mapped to an audio control command.

| Gesture | Detected Feature | Audio Action |
|---|---|---|
| Open palm | Five fingers extended | Play / enable audio |
| Closed fist | No fingers extended | Stop / mute audio |
| Swipe up | Upward hand motion | Increase volume |
| Swipe down | Downward hand motion | Decrease volume |
| Pinch | Thumb and index close together | Apply pitch/filter effect |

## Latency and Filtering

To avoid unstable gesture switching, the system can use a small smoothing window over the most recent classifications. A gesture is only accepted if it is detected consistently across multiple frames. This reduces false triggers while still keeping the system responsive enough to meet the latency KPI.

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

**The dashboard receives data through a PC bridge. The base node sends gesture and audio state data to the PC over USB serial. A Python bridge running on the PC then publishes this data to the Tago.io MQTT broker over Wi-Fi. This avoids requiring Wi-Fi support directly on the XIAO nRF52840 while still allowing the project to demonstrate IoT-style dashboard integration.

| Parameter | Value |
|---|---|
| Platform | Tago.io |
| Local link | USB serial from base node to PC |
| Internet link | MQTT over Wi-Fi from PC bridge to Tago.io |
| Authentication | Tago.io device token |
| Data | Gesture ID + audio parameter values as JSON payload |
| Dashboard | Tago.io widgets such as gesture log, current gesture display, and audio parameter graph |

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
| **Zephyr BLE NUS (`bluetooth/services/nus.h`)** | Nordic UART Service used as the communication channel between camera node (peripheral, NUS TX) and base node (central, NUS RX) — provides a reliable byte-stream interface over BLE without needing a custom GATT profile |


---

# Equipment

| Item | Quantity | Purpose |
|---|---|---|
| Seeed Studio XIAO nRF52840 | 2 | Camera node MCU and base node MCU |
| Arducam Mini or ESP32-CAM | 1 | Image capture for gesture detection |
| Speaker / audio output module | 1 | Audio actuator at base node |
| USB cables | 2 | Power and programming |
| Breadboard and jumper wires | 2 sets | Prototyping connections |
| PC | 1 | Dashboard hosting |


# Task Allocation Timeline
<img width="1291" height="481" alt="Online Gantt 20260512" src="https://github.com/user-attachments/assets/26d4e198-86e5-4bdb-a281-c10b7fa8a27c" />

