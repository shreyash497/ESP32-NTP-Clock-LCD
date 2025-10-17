# ESP32 NTP Clock with LCD

This project uses an **ESP32** and a **16x2 I2C LCD** to display real-time date and time fetched from an **NTP server**.

## 🧰 Components
- ESP32 Dev Board  
- 16x2 I2C LCD (0x27 address)  
- WiFi connection  

## ⚙️ Features
- Fetches real-time date and time via NTP  
- Displays both **date** and **time** on LCD  
- Also prints to Serial Monitor  
- Automatic time synchronization

## 🔌 Circuit Connections
| LCD Pin | ESP32 Pin |
|----------|-----------|
| VCC | 5V |
| GND | GND |
| SDA | 21 |
| SCL | 22 |






