# codeAlpha-internship-task-1
# 🏥 Smart Biomedical Temperature Monitoring and Alert System using Arduino

## 📌 Overview
The **Smart Biomedical Temperature Monitoring and Alert System** is an Arduino-based IoT simulation developed to monitor temperature in real time using a **TMP36 temperature sensor**. The measured temperature is displayed on a **16×2 LCD display**, and when the temperature exceeds a predefined threshold, a **buzzer** is activated and a warning message is displayed.

This project demonstrates the basic concept of biomedical patient temperature monitoring and can be extended into a real-time healthcare monitoring system.

---

## 🎯 Objective
To design and simulate a smart biomedical temperature monitoring system that continuously measures temperature, displays the readings, and alerts users when the temperature exceeds a safe limit.

---

## 🛠 Components Used
- Arduino Uno
- TMP36 Temperature Sensor
- 16×2 LCD Display
- Potentiometer (LCD Contrast Control)
- Piezo Buzzer
- Breadboard
- Jumper Wires

---

## 💻 Software Used
- Tinkercad Circuits
- Arduino IDE
- GitHub

---

## ⚙️ Working Principle
1. The TMP36 sensor continuously measures the surrounding temperature.
2. Arduino reads the analog voltage from the sensor.
3. The voltage is converted into temperature (°C).
4. The current temperature is displayed on the LCD.
5. If the temperature exceeds the preset threshold (e.g., **37°C**), the LCD displays **"WARNING!"** and the buzzer is activated.
6. When the temperature falls below the threshold, the warning is removed and the buzzer is turned OFF.

---

## ✨ Features
- Real-time temperature monitoring
- LCD display for live temperature readings
- Automatic high-temperature alert
- Audible buzzer warning
- Simple biomedical IoT simulation
- Easy to expand for cloud-based monitoring

---

## 🏥 Biomedical Applications
- Patient temperature monitoring
- Fever detection systems
- Hospital bedside monitoring
- Home healthcare monitoring
- Medical alert devices

---

## 📷 Project Output

### Normal Condition
- LCD displays current temperature.
- Buzzer remains OFF.

### High Temperature Condition
- LCD displays **"WARNING!"**
- Buzzer turns ON.

---

## 📁 Repository Structure

```
CodeAlpha_Sensor_Based_Simulation/
│── Arduino_Code.ino
│── Circuit.png
│── Normal_Output.png
│── Warning_Output.png
│── README.md
```

---

## 🚀 Future Enhancements
- ESP8266/ESP32 IoT integration
- Mobile app notifications
- Cloud data storage
- Temperature trend analysis
- Integration with pulse and SpO₂ sensors

---

## 🎓 Conclusion
This project demonstrates a simple yet effective biomedical temperature monitoring system using Arduino. It provides real-time temperature measurement with visual and audible alerts, making it suitable as an educational prototype for biomedical engineering and IoT healthcare applications.


## 📜 License

This project was developed for educational purposes as part of the CodeAlpha IoT Internship.
---

## 👩‍💻 Developed By
**SANDHIYA B**  
Biomedical Engineering Student  
Sona College of Technology

**Internship:** CodeAlpha IoT Internship
