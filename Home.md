# Blue-Mneme

## Long Title
Camera-Based Smart Waste Classification and Sorting System

## Short Title
Blue-Mneme

## Project Topic
A) Camera Topics

## Project Overview

Blue-Mneme is a smart embedded waste classification system that uses a camera module to identify discarded items and assist users in sorting waste correctly. The system uses an ESP32-CAM or Arducam to capture an image of an item placed in front of the device. The image is processed to classify the item into waste categories such as paper, plastic, organic waste, or general waste.

After classification, the system provides feedback through an actuator, such as a servo motor, LED indicator, buzzer, or display. The system also sends classification results wirelessly to a base node or dashboard, where waste trends can be visualised over time.

The motivation for this project is to reduce incorrect waste disposal by giving immediate feedback to users. Incorrect sorting can contaminate recycling streams and reduce the efficiency of waste management systems. Blue-Mneme aims to provide a low-cost embedded solution that combines camera sensing, wireless communication, Zephyr RTOS, and basic image classification.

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

