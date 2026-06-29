# Automatic-traffic-light-system

An **Arduino-based Automatic Traffic Light System** that simulates the operation of a real-world traffic signal using three LEDs. The system automatically switches between **Red**, **Yellow**, and **Green** lights at predefined time intervals without any manual intervention. This project demonstrates the fundamentals of digital output control, timing, and embedded system programming.

---

## 📌 Features

- 🚦 Automatic traffic signal operation
- 🔴 Red LED indicates Stop
- 🟡 Yellow LED indicates Wait
- 🟢 Green LED indicates Go
- ⏱️ Automatic timed switching between signals
- ⚡ Simple, low-cost, and beginner-friendly project

---

## 🛠️ Technologies Used

### Hardware

- Arduino Uno
- Red LED
- Yellow LED
- Green LED
- 220Ω Resistors

### Programming Language

- Embedded C (Arduino)

---

## 📂 Project Structure

```
Automatic-Traffic-Light-System/
│
├── Automatic_Traffic_Light_System.ino
├── README.md
├── LICENSE
├── Images/
│   ├── Circuit_Diagram.png
│   ├── Simulation.png
│   └── Output.jpg
├── Video/
│   └── Demo.mp4
└── Documents/
    └── Project_Report.pdf
```

---

## 🔌 Circuit Connections

| Component | Arduino Pin |
|-----------|-------------|
| Red LED | D13 |
| Yellow LED | D12 |
| Green LED | D11 |
| GND | Arduino GND |

> **Note:** Connect each LED in series with a **220Ω resistor**.

---

## 🚀 How to Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/YourUsername/Automatic-Traffic-Light-System.git
```

### 2. Open the Project

Open the `Automatic_Traffic_Light_System.ino` file in the Arduino IDE.

### 3. Connect the Hardware

Connect the LEDs and resistors according to the circuit diagram.

### 4. Upload the Code

Select:

- **Board:** Arduino Uno
- **Port:** Your Connected COM Port

Click **Upload**.

### 5. Observe the Output

The LEDs automatically cycle through the following sequence:

- 🔴 Red – Stop
- 🟡 Yellow – Wait
- 🟢 Green – Go

The sequence repeats continuously.

---

## 📸 Screenshots

Add your project screenshots inside the **Images** folder.
<img width="922" height="836" alt="traffic light system" src="https://github.com/user-attachments/assets/46a485d8-d66d-4307-9e6c-3763f3b1f31b" />

```
Images/
├── Simulation.png
├── Circuit_Diagram.png
└── Output.jpg
```

---

## 🎥 Demo Video

Store your project demonstration video in the **Video** folder.

```
Video/
└── Demo.mp4
```

---

## 🔮 Future Improvements

- Four-way intersection traffic control
- Pedestrian crossing button
- Countdown timer using a 7-segment display
- Vehicle detection using IR or ultrasonic sensors
- Emergency vehicle priority system
- IoT-based remote monitoring
- AI-based adaptive traffic signal control
- Solar-powered traffic light system

---

## 👩‍💻 Author

**Pavithra P**

Electronics and Communication Engineering Student

Interested in Embedded Systems, IoT, and AI-based Smart Solutions.

**GitHub:**  
https://github.com/YourUsername



---

## 🤝 Support

If you found this project helpful, please give this repository a ⭐ on GitHub.

Your support motivates me to build and share more Embedded Systems and IoT projects.

---

