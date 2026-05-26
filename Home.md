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

The system uses an Arducam Mega 5MP camera connected to a Seeed Studio XIAO nRF52840 platform running Zephyr RTOS. The captured images are forwarded from the node to a PC over USB serial, where python processes the gestures using OpenCV and MediaPipe Hands. This information is then forwarded to Tago.io via MQTT for real time dashboard visualisation of key statistics.

Detected gestures are mapped to audio effects such as:
- Volume adjustment
- Pitch shifting
- Filter modulation
- Playback control
- Audio distortion/reverb effects

Gesture command packets are transmitted wirelessly via BLE NUS from the camera node to the base node, which applies audio modifications through a connected speaker. The base node also processes this audio into an array representation, which is displayed as an oscilloscope style waveform on an 8x32 LED matrix.

The motivation for this project is to explore embedded real time vision systems, BLE wireless communication, and human-computer interaction through expressive gesture based audio control.


---

# Team Members and Roles

## Vaibhav Rana
I am responsible for the Zephyr RTOS firmware development across both nodes, including BLE NUS configuration, inter-node communication, and audio output control via PWM. I will manage the low-level hardware integration between the camera module and the nRF52840, and ensure reliable packet delivery between the camera node and base node.


## Zach Adams
I am responsible for the computer vision pipeline on the camera node, including image capture, gesture feature extraction, and rule based gesture classification. I will also develop and configure the Tago.io dashboard and the Python bridge that forwards gesture and audio data from the base node to the cloud.
 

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
A web dashboard must display the current gesture state.

**KPI:** Dashboard data refreshes within 1 second of a gesture event.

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
flowchart LR
    subgraph CameraNode["Camera Node / Mobile Node"]
        CAM["Arducam Camera"]
        UART_TX["UART Frame Streamer<br/>Header + JPEG Payload + Footer"]
        UART_RX["UART Gesture Receiver"]
        BLE_ADV["BLE NUS Peripheral<br/>Advertises as zv_mp"]
        BLE_PKT["Build Gesture Packet<br/>[0x66][gesture_id][latency][0x55]"]
    end

    subgraph PCBridge["PC Bridge / Python Application"]
        FRAME_RX["Read JPEG Frames over Serial"]
        DECODE["Decode JPEG with OpenCV"]
        MP["MediaPipe Gesture Recognition"]
        COMBO["Gesture Combination Mapping<br/>Left + Right hand to gesture_id"]
        TAGO["TagoIO Dashboard Upload<br/>FPS, throughput, gestures"]
    end

    subgraph BaseNode["Base Node"]
        BLE_SCAN["BLE Scanner<br/>Find target name: zv_mp"]
        NUS_CLIENT["BLE NUS Client<br/>Subscribe to notifications"]
        PARSER["Parse 5-byte Gesture Packet"]
        LATENCY["Calculate Total Latency<br/>camera latency + base latency"]
        AUDIO["PWM Audio Output"]
        LED["LED Matrix Visualisation<br/>Wave / Fast Wave / Pulse / Off"]
    end

    CAM --> UART_TX
    UART_TX -- "JPEG frame over USB serial" --> FRAME_RX
    FRAME_RX --> DECODE
    DECODE --> MP
    MP --> COMBO
    COMBO -- "gesture_id byte over USB serial" --> UART_RX
    COMBO --> TAGO

    UART_RX --> BLE_PKT
    BLE_PKT -- "BLE NUS notification" --> NUS_CLIENT

    BLE_ADV -. "advertises name + NUS UUID" .-> BLE_SCAN
    BLE_SCAN --> NUS_CLIENT
    NUS_CLIENT --> PARSER
    PARSER --> LATENCY
    LATENCY --> AUDIO
    LATENCY --> LED
```
### BLE Gesture Packet Format

| Field | Size | Example | Description |
|---|---:|---|---|
| Start byte | 1 byte | `0x66` | Marks the beginning of a packet |
| Gesture ID | 1 byte | `0x02` | Identifies the recognised gesture |
| Timestamp | 2 bytes | `0x02 0x56` | Time from camera node processing (ms) |
| End byte | 1 byte | `0x55` | Marks the end of a packet |

### Example Gesture IDs

| Gesture ID | Gesture | Audio Action |
|---:|---|---|
| `0x00` | Thumb Up | Default/other gesture sound: low beep pattern `150 Hz, pause, 150 Hz` |
| `0x01` | Victory | Victory sound: two short `1000 Hz` beeps + LED pulse |
| `0x02` | Closed fist | Closed fist sound: low `220 Hz` tone + LED matrix off |
| `0x03` | Thumb Down | Swipe-down sound: descending tone pattern `880 → 660 → 550 → 440 Hz` + normal wave |
| `0x04` | ILoveYou | Default/other gesture sound: low beep pattern `150 Hz, pause, 150 Hz` |
| `0x05` | Open palm | Open-palm sound: ascending tone pattern `440 → 660 → 880 Hz` + normal wave |
| `0x06` | Pointing Up | Swipe-up sound: ascending tone pattern `440 → 550 → 660 → 880 Hz` + fast wave |
| `0x07` | Thumb Up (Left) + Thumb Up (Right) | Default/other gesture sound: low beep pattern `150 Hz, pause, 150 Hz` |
| `0x08` | Open Palm (Left) + Closed Fist (Right) | Default/other gesture sound: low beep pattern `150 Hz, pause, 150 Hz` |
| `0x09` | Victory (Left) + Thumb Up (Right) | Default/other gesture sound: low beep pattern `150 Hz, pause, 150 Hz` |
| `0x10` | Closed Fist (Left) + Closed Fist (Right) | Default/other gesture sound: low beep pattern `150 Hz, pause, 150 Hz` |
| `0x11` | Not currently assigned | Not supported by current base code; packet would be ignored as invalid gesture ID |
| `0x12` | Not currently assigned | Not supported by current base code; packet would be ignored as invalid gesture ID |
| `0x13` | Not currently assigned | Not supported by current base code; packet would be ignored as invalid gesture ID |
| `0x14` | Not currently assigned | Not supported by current base code; packet would be ignored as invalid gesture ID |
| `0x15` | Not currently assigned | Not supported by current base code; packet would be ignored as invalid gesture ID |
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

**Sensor:** Arducam Mega 5MP connected to XIAO nRF52840 via SPI 
**Data Type:** RGB image frames at 5-15 fps
**Integration:** The camera module captures frames continuously and passes them to the XIAO nRF52840 camera node for transmission to the PC. The camera node runs a lightweight RTOS pipeline responsible only for frame capture and serial forwarding.
The PC performs all gesture recognition using MediaPipe Hands and OpenCV. Landmark data is extracted and classified into gesture IDs. These are then transmitted to the base node via BLE NUS.

## Audio Actuator

**Actuator:** Speaker connected to base node via PWM audio
**Data Type:** Audio effect control commands (gesture ID + parameter value) received over BLE  
**Integration:** The base node receives BLE packets from the camera node, decodes the gesture command, and applies the corresponding audio effect to the active audio stream

## LED Matrix (8x32)
The LED matrix is implemented as an oscilloscope style waveform display, representing audio amplitude over time.
- Audio signal is sampled at low frequency
- Envelope is extracted (absolute amplitude)
- Mapped across 32 columns
- Vertical height corresponds to signal intensity
This provides real time visual feedback of gesture driven audio changes.

## Web Dashboard

**Interface:** Tago.io cloud dashboard  
**Data:** Receives gesture events via MQTT, published by a Python bridge running on a PC  
**Integration:** A python script on the PC processes gesture data and publishes it to the Tago.io MQTT broker over Wi-Fi.

---
# Algorithms Used

## Latency and Filtering

To avoid unstable gesture switching, the system can use a small smoothing window over the most recent classifications. A gesture is only accepted if it is detected consistently across multiple frames. This reduces false triggers while still keeping the system responsive enough to meet the latency KPI.

---

# Wireless Network Communications

## Network Topology

The system uses a **star topology** with two nodes:

- **Camera Node** (peripheral): XIAO nRF52840 with camera captures and classifies gestures, transmits commands over BLE NUS
- **Base Node** (central): XIAO nRF52840 receives BLE NUS data, drives audio output and outputs the audio waveform on an LED matrix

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
| **Zephyr PWM API (`zephyr/drivers/pwm.h`)** | PWM-based audio signal generation on the base node for speaker output, allowing software-controlled frequency and duty cycle manipulation for audio effects |
| **Zephyr SPI API** | Camera module interface for frame data transfer from the Arducam/ESP32-CAM to the nRF52840 |


---

# Equipment

| Item | Quantity | Purpose |
|---|---|---|
| Seeed Studio XIAO nRF52840 | 2 | Camera node MCU and base node MCU |
| Arducam Mega 5MP | 1 | Image capture for gesture detection |
| Analog Speaker | 1 | Audio actuator at base node |
| USB cables | 2 | Power and programming |
| Breadboard and jumper wires | 2 sets | Prototyping connections |
| PC | 1 | Dashboard hosting |


# Task Allocation Timeline
<img width="1291" height="481" alt="Online Gantt 20260512" src="https://github.com/user-attachments/assets/26d4e198-86e5-4bdb-a281-c10b7fa8a27c" />

