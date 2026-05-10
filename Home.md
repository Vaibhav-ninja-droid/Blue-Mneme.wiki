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
**Role:** Embedded software, wireless communication, and system integration.

**Contribution Justification:**  
Vaibhav will be responsible for implementing the embedded software structure, integrating Zephyr RTOS features, and ensuring communication between the camera node, base node, and dashboard. This includes helping define the message protocol, managing sensor data flow, and contributing to system testing and debugging.

## Zach Adams
**Role:** Camera module integration, image capture, and classification pipeline.

**Contribution Justification:**  
Zach will focus on integrating the ESP32-CAM or Arducam module and designing the image capture process. He will contribute to the image classification workflow, including determining how captured images are processed and how classification results are generated or transmitted.

## Third Team Member
**Role:** Dashboard, actuator control, and project documentation.

**Contribution Justification:**  
The third team member will assist with visualising classification results, implementing actuator feedback, and maintaining the project wiki. This includes developing the dashboard or PC/mobile visualisation and helping document progress, diagrams, KPIs, and testing outcomes.

---

# 2. Project Scenario

A user approaches a smart waste station and places a discarded item in front of the camera. The camera node captures an image of the item and either processes it locally or sends the image/data to a base node for classification. The system classifies the waste type and provides immediate feedback to the user.

For example:
- If the item is classified as plastic, a blue LED may turn on and the dashboard records a plastic item.
- If the item is classified as paper, a different LED or servo direction may be used.
- If the system is uncertain, it can alert the user through a buzzer or display message.

This creates a practical embedded IoT system that supports better waste sorting decisions.

---

# 3. Project Deliverables and KPIs

## Deliverable 1: Camera-based item capture
**KPI:** The camera node should capture a usable image of an item placed in front of it within 3 seconds of detection or user input.

## Deliverable 2: Waste classification result
**KPI:** The system should classify items into at least 3 categories, such as paper, plastic, and organic/general waste, with a target accuracy of at least 70% in controlled testing.

## Deliverable 3: Wireless communication between nodes
**KPI:** Classification results should be transmitted from the camera node to the base node or dashboard with at least 90% successful message delivery during testing.

## Deliverable 4: Actuator-based user feedback
**KPI:** The system should activate the correct actuator response, such as LED, buzzer, display, or servo movement, within 2 seconds of receiving the classification result.

## Deliverable 5: Dashboard or visualisation
**KPI:** The dashboard should display at least the latest classification result, timestamp, waste category, and running count of each waste type.

## Deliverable 6: Zephyr RTOS integration
**KPI:** The system should use at least two Zephyr RTOS features, such as threads, message queues, timers, work queues, device drivers, or networking libraries, with clear documentation of their purpose.

---

# 4. System Overview

## Hardware Architecture

The system consists of the following components:

- Camera node using ESP32-CAM or Arducam
- Base node running Zephyr RTOS
- Wireless communication link between camera node and base/dashboard
- Actuator feedback system such as LED, buzzer, servo motor, or display
- PC/mobile dashboard for visualising waste classification results

## Hardware Block Diagram

```text
+-------------------+        Wireless/MQTT/BLE/Wi-Fi        +-------------------+
|                   |  ----------------------------------->  |                   |
| Camera Node       |                                        | Base Node         |
| ESP32-CAM/Arducam |                                        | Zephyr RTOS       |
|                   |                                        |                   |
| - Camera sensor   |                                        | - Message parser  |
| - Image capture   |                                        | - Data logging    |
| - Pre-processing  |                                        | - Dashboard link  |
+-------------------+                                        +---------+---------+
                                                                      |
                                                                      |
                                                                      v
                                                            +-------------------+
                                                            | Dashboard / App   |
                                                            |                   |
                                                            | - Latest result   |
                                                            | - Waste counts    |
                                                            | - System status   |
                                                            +-------------------+

                                                                      |
                                                                      v
                                                            +-------------------+
                                                            | Actuator Feedback |
                                                            |                   |
                                                            | - LED indicator   |
                                                            | - Buzzer          |
                                                            | - Servo/display   |
                                                            +-------------------+