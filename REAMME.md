Line Follower Robot

Project Overview
This project involves the **design and development of an autonomous line follower robot** capable of accurately following a predefined trajectory using **infrared (IR) sensors**.

The robot processes real-time sensor data to adjust its motion dynamically, ensuring stable and precise path tracking. The project highlights core concepts in **robotics, embedded systems, and control engineering**, combining both hardware and software design.

---

 Key Features
 **Autonomous trajectory following** using IR sensors  
 **Real-time motor control** for smooth motion  
 **PD control algorithm** for improved stability and accuracy  
 **Embedded decision-making** based on sensor feedback  
 **Mechanical design** modeled using SOLIDWORKS  

---

System Architecture

Hardware Components
- 1× **Arduino Mega ADK**  
- 1× **Battery holder**  
- 3× **Batteries**  
- 5× **IR sensors**  
- 1× **L298N dual H-bridge motor driver**  
- 2× **DC motors (12V, 130 RPM)**  
- **Plastic wheels**

Software Components
- Arduino embedded firmware  
- PD (Proportional–Derivative) control algorithm  
- Sensor data acquisition and filtering  
- Motor speed and direction control  

How It Works
1. IR sensors detect the contrast between the line and the surface  
2. Sensor data is processed by the Arduino in real time  
3. The PD controller calculates correction values  
4. Motor speeds are adjusted accordingly  
5. The robot follows the line smoothly and accurately  
Component List
