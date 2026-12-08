# 🚗 Autonomous RC Car (Embedded Linux - CSC615)

## 👨‍💻 Team Members
- Carlos Michael Rodriguez-Malak  
- Rakshitha Babu  
- Kaitlyn Ashby  
- Jia Jun Yang  

## 📌 Project Overview
This project involved designing and building a **self-driving RC car** capable of autonomous navigation using embedded Linux systems.  

The car was designed to:
- Follow a black line using multiple line sensors
- Detect colors and execute specific behaviors
- Avoid obstacles using ultrasonic sensors
- Recover and return to the track after detours
- Operate fully autonomously using custom control logic

---

## ⚙️ Technologies & Tools
- **Hardware**
  - Raspberry Pi Zero
  - WaveShare Motor HAT
  - DC Motors
  - Ultrasonic Sensors (HC-SR04)
  - Line Sensors (TCRT5000)
  - RGB Color Sensor (TCS34725)

- **Software**
  - C Programming
  - pigpio (GPIO control)
  - Linux I2C interface (`linux/i2c-dev.h`)
  - PWM motor control

---

## 🧠 System Architecture

The system was designed using a **modular approach**:
- **Sensor Module** – Reads line, color, and distance data
- **Motor Module** – Controls speed and direction using PWM
- **Main Control Loop** – Processes sensor input and determines movement

### Control Flow
1. Initialize all hardware components
2. Wait for start signal (button / green detection)
3. Enter continuous loop:
   - Read all sensors
   - Process environment conditions
   - Adjust motor speeds accordingly
4. Stop when end condition is met
5. Clean up GPIO resources

---

## 🚗 Core Features

### Line Following
- Utilized **7 line sensors** for accurate detection
- Differential motor control for smooth steering
- Adaptive turning based on sensor positioning

### Color Detection
- RGB sensor used to classify colors via thresholds
- Example behaviors:
  - **Red** → Stop for a fixed duration
  - **Green** → Start/Stop trigger

### Obstacle Avoidance
- Ultrasonic sensors detect objects ahead
- Car reroutes by turning and tracing around obstacles
- Returns to track when line is detected again

---

## 🔌 Hardware Configuration

### Pin Assignments

#### Button
- Physical Pin 18 → pigpio pin 24

#### Line Sensors (7 total)
- Pins: 5, 27, 22, 10, 9, 11, 6

#### Ultrasonic Sensors
- Front Sensor:
  - Trigger → pin 26
  - Echo → pin 19
- Left Sensor:
  - Trigger → pin 16
  - Echo → pin 20

#### Color Sensor
- SDA → pin 2  
- SCL → pin 3  

---

## 🔧 Components Used
- 2x DC Motors  
- 2x Ultrasonic Sensors (HC-SR04)  
- 7x Line Sensors (TCRT5000)  
- 1x RGB Color Sensor (TCS34725)  
- WaveShare Motor HAT  
- Raspberry Pi Zero  
- 9V Battery + Portable Battery  
- Custom 3D-printed mounts  
- Proto board for soldered connections  

---

## 🏗️ Build Design

- Multi-layer chassis:
  - Bottom: motors & wheels
  - Middle: battery
  - Top: Raspberry Pi + motor controller
- Custom mounts for sensors ensured alignment and stability
- Clean wiring achieved using soldered proto board

---

## ⚠️ Challenges & Solutions

### Hardware Constraints
- Initial 3D design exceeded printer size → switched to prebuilt chassis  
- Adapted to different motor configurations  

### Motor Issues
- Attempted encoder-based motors → incompatible design  
- Reverted to TT motors (no encoder feedback)  
- Adjusted algorithm to rely solely on PWM control  

### Sensor Accuracy
- Initial 5 sensors caused false readings  
- Expanded to **7 sensors** for improved reliability  

### Hardware Failures
- Burned motor due to excessive speed → replaced  
- Raspberry Pi fried due to metal contact → switched to Pi Zero  

### Testing Limitations
- Restricted lab access → built custom test track  
- Networking and display issues slowed debugging  

### Mechanical Issues
- Car stuck on track seams  
- Solutions:
  - Increased power supply
  - Adjusted sensor casing
  - Manual track adjustments  

---

## ✅ What Worked Well
- Parallel testing using multiple Raspberry Pi boards  
- Strong adaptability to unexpected hardware/software challenges  
- Effective teamwork under time constraints  

---

## 📚 Libraries Used
- pigpio (GPIO control)  
- WaveShare Motor HAT drivers (modified)  
- TCS34725 sensor libraries  
- Standard C libraries:
  - `signal.h`
  - `unistd.h`
  - `math.h`
  - `stdatomic.h`
- Linux I2C interface (`linux/i2c-dev.h`)  

---

## 🚀 My Contributions (Carlos Rodriguez-Malak)
- Helped implement **sensor integration logic**
- Contributed to **motor control and PWM tuning**
- Assisted in **debugging hardware failures** (motors, Raspberry Pi issues)
- Participated in **system testing and optimization**
- Contributed to **overall control loop logic and system behavior**

---

## 📄 Full Report
For full documentation and diagrams, see the complete report:  
👉 `/docs/AutonomousCarReport.pdf`

---

## 🎥 Future Improvements
- Add encoder-based motor feedback for precision control  
- Improve obstacle avoidance with path planning  
- Optimize sensor fusion for smoother navigation  
- Add wireless monitoring/debugging interface  

---
