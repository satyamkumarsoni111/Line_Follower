# Line Follower Robot Car 🚗🤖

An **Arduino-based Line Follower Robot** that follows a black line using IR sensors and adjusts its movement in real-time.

This project uses **two IR sensors and L298N motor driver** to control the robot's direction based on line detection.

---

## 📌 Features

* Automatic line following using IR sensors
* Real-time left/right correction
* Speed control using PWM
* Optimized motor performance using PWM frequency tuning
* Fully autonomous robot

---

## 🛠 Components Used

* Arduino UNO
* IR Sensor Module (2)
* L298N Motor Driver
* BO Motors
* Robot Chassis
* Wheels
* Battery Pack
* Jumper Wires

---

## 🔌 Pin Connections

### IR Sensors

| IR Sensor        | Arduino Pin |
| ---------------- | ----------- |
| Right Sensor OUT | 11          |
| Left Sensor OUT  | 12          |
| VCC              | 5V          |
| GND              | GND         |

---

### L298N Motor Driver

#### Right Motor

| L298N Pin | Arduino Pin |
| --------- | ----------- |
| ENA       | 6           |
| IN1       | 7           |
| IN2       | 8           |

#### Left Motor

| L298N Pin | Arduino Pin |
| --------- | ----------- |
| ENB       | 5           |
| IN3       | 9           |
| IN4       | 10          |

---

### Power Supply

* Battery **+ → L298N 12V**
* Battery **– → L298N GND**
* Connect **L298N GND → Arduino GND**

---

## ⚙️ Working Principle

1. The robot uses **two IR sensors** to detect the black line.
2. Sensor readings:

   * **LOW LOW → Move Forward**
   * **HIGH LOW → Turn Right**
   * **LOW HIGH → Turn Left**
   * **HIGH HIGH → Stop**
3. Motors are controlled using the **L298N driver**.
4. Speed is controlled using PWM (`analogWrite`).
5. PWM frequency is increased for smoother motor control at lower speeds.

---

## ⚡ Special Feature in Code

* PWM frequency is increased using:

```cpp
TCCR0B = TCCR0B & B11111000 | B00000010;
```

This helps:

* Motors run smoothly at lower speed
* Better control of robot movement

---

## 📂 Project Structure

Line_Follower_Robot
│
├── line_follower_code.ino
├── circuit_diagram.png
├── robot.jpg
└── README.md

---

## ▶️ How to Run

1. Install Arduino IDE
2. Connect Arduino to your system
3. Upload the code
4. Connect components as per pin diagram
5. Power the robot

The robot will automatically follow the line.

---

## 📸 Project Demo

(Add your images/videos here)

Example:

![Robot](robot.jpg)

---

## 🚀 Future Improvements

* Implement PID control for smoother turns
* Add more IR sensors
* Combine with obstacle avoidance
* Add Bluetooth/WiFi control

---

## 👨‍💻 Author

**Satyam Kumar Soni**

B.Tech CSE (AI/ML) Student
Interested in Robotics and AI

GitHub:
https://github.com/satyamkumarsoni111

---

⭐ If you like this project, don’t forget to star the repo!
