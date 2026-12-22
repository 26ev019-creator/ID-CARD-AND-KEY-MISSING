# 🔑 FindMate – Smart ID Card and Key Finder

## 📌 Project Overview

**FindMate** is a smart object identification and finding system developed to address the common problem of misplacing essential personal belongings such as ID cards and keys.

Losing frequently used items can cause inconvenience, waste time, and create unnecessary stress, especially in educational institutions and workplaces.

This project introduces an RFID-based identification system using an ESP32 microcontroller and an RFID reader to identify tagged objects. The system provides visual and audio indications to help recognize the registered item.

## 🎯 Objectives

- To develop a smart solution for identifying misplaced keys and ID cards.
- To implement RFID technology for object identification.
- To use an ESP32 microcontroller for system control.
- To provide visual indications using LEDs.
- To provide audio alerts using a buzzer.
- To reduce the time spent searching for frequently misplaced belongings.

## ⚙️ Key Features

- **RFID-Based Identification:** Uses RFID tags to identify registered objects.
- **ESP32 Integration:** Uses an ESP32 microcontroller as the main control unit.
- **LED Indication:** Green and red LEDs provide visual status indications.
- **Audio Alert:** A buzzer provides an alert during the identification process.
- **Compact Prototype:** Designed using simple and affordable electronic components.
- **Expandable Design:** Can be enhanced to support additional personal belongings.

## 🛠️ Components Used

| Component | Purpose |
|---|---|
| ESP32 Development Board | Main microcontroller |
| RC522 RFID Reader | Reads RFID tags |
| RFID Tag | Identifies the tagged object |
| Buzzer | Provides audio indication |
| Green LED | Indicates successful identification |
| Red LED | Indicates an unrecognized tag |
| 1 kΩ Resistors | LED current limiting |
| Breadboard | Circuit connections |
| Jumper Wires | Electrical connections |

## 🔄 Working Principle

1. The ESP32 is initialized and communicates with the RC522 RFID reader.
2. The RFID reader scans the RFID tag presented near it.
3. The ESP32 receives the unique identification number (UID) of the tag.
4. The received UID is compared with the registered UID stored in the program.
5. If the UID matches the registered tag, the green LED and buzzer provide the corresponding indication.
6. If the UID does not match, the red LED indicates an unrecognized tag.

## 💻 Technologies Used

- Arduino IDE
- Embedded C / Arduino Programming
- ESP32
- RFID Technology
- SPI Communication
- RC522 RFID Module

## 📚 Software Requirements

- Arduino IDE
- ESP32 Board Package
- MFRC522 RFID Library
- SPI Library

## 🔌 Hardware Architecture

**Input:**
- RFID Tag

**Processing:**
- RC522 RFID Reader
- ESP32 Microcontroller

**Output:**
- Green LED
- Red LED
- Buzzer

## 🌍 Applications

- Educational institutions
- Offices and workplaces
- Personal key identification
- Smart storage systems
- Identification of frequently misplaced belongings

## 🚀 Future Enhancements

- Integration of Bluetooth connectivity for mobile notifications.
- Development of a mobile application for item tracking.
- Addition of GPS-based location assistance where suitable.
- Integration of a wireless alert system.
- Expansion to identify multiple personal belongings.
- Development of a compact and portable product.

## 🎓 Project Domain

**Internet of Things (IoT) | Embedded Systems | RFID Technology | Smart Identification Systems**

## 👩‍💻 Project Purpose

FindMate is developed as a beginner-friendly engineering prototype to demonstrate how RFID technology and microcontrollers can be integrated to solve everyday problems.

The project aims to provide a foundation for developing smarter and more convenient personal item identification systems.

---

**FindMate – Making Misplaced Items Easier to Identify!** 🔑
