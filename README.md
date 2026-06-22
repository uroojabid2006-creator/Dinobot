# 🦖 DinoBot – Electromechanical System for Autonomous Chrome Dino Gameplay

DinoBot is an Arduino-based electromechanical system that autonomously plays the Google Chrome Dino game. By combining optical sensing with mechanical actuation, the system detects obstacles on the screen and physically triggers jump actions without human intervention.

The project demonstrates the integration of embedded systems, sensor feedback, and servo-driven mechanisms to automate real-time gameplay.

---

## ✨ Features

### 🔍 Real-Time Obstacle Detection

* Uses an LDR sensor to monitor screen brightness.
* Detects incoming obstacles based on light intensity variations.
* Provides fast and reliable response.

### ⚙️ Automatic Calibration

* Measures ambient screen brightness during startup.
* Dynamically sets a detection threshold.
* Adapts to different lighting conditions.

### 🦾 Servo-Based Mechanical Actuation

* Physically simulates keyboard input.
* Fast and repeatable jump actions.
* Adjustable servo angles for optimized performance.

### 🎮 Autonomous Gameplay

* Continuous obstacle monitoring.
* Automatic jump execution.
* Hands-free operation.

---

## 🛠 Hardware Components

| Component                       |    Quantity |
| ------------------------------- | ----------: |
| Arduino Uno/Nano                |           1 |
| LDR (Light Dependent Resistor)  |           1 |
| Servo Motor (SG90)              |           1 |
| Resistors                       |           1 |
| Jumper Wires                    | As Required |
| Power Supply                    |           1 |
| Mechanical Key Press Attachment |           1 |

---

## ⚙️ Working Principle

1. During startup, the system calibrates itself based on the screen's background brightness.
2. The LDR continuously monitors the game display.
3. When an obstacle passes through the sensing area, the light intensity decreases.
4. The Arduino detects this change and commands the servo motor.
5. The servo mechanically presses the jump key.
6. The dinosaur successfully avoids the obstacle.

---

## 🔌 Pin Configuration

| Arduino Pin | Component   |
| ----------- | ----------- |
| A0          | LDR Sensor  |
| D6          | Servo Motor |

---

## 🚀 Technologies Used

* Arduino IDE
* Embedded C/C++
* Servo Motor Control
* Analog Sensor Interfacing
* Electromechanical System Design

---

## 📈 Applications

* Embedded Systems Projects
* Automation Demonstrations
* Human-Computer Interaction
* Sensor-Based Control Systems
* Mechatronics and Robotics Education

---

## 🔮 Future Improvements

* Adaptive obstacle prediction algorithms.
* High-speed response optimization.
* OLED display for system monitoring.
* Machine learning-based gameplay enhancement.
* Multi-sensor obstacle detection.
* Adjustable sensitivity control.

---

## 📸 Project Preview

<img width="163" height="280" alt="image" src="https://github.com/user-attachments/assets/e3738305-7b6f-4ae4-a4e4-3b847cbf7fcc" />


---
