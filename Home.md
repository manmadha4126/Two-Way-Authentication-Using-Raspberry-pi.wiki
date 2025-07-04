# Two-Way Authentication System Using Raspberry Pi

Welcome to the official documentation of our published project: **Two-Way Authentication Using Raspberry Pi** (IJNRD, Vol 8, Issue 11, Nov 2023).

## 🔐 Overview

This project enhances physical access control by combining:
- Biometric fingerprint authentication
- Environmental sensor validation (DHT22)
- Cloud-based OTP (Firebase)
- Mobile app interaction

It allows secure two-way authentication: user ↔ system.

## 📦 Hardware Components
- Raspberry Pi 3/4
- GT511C3 Fingerprint sensor
- DHT22 Temperature/Humidity sensor
- Buzzer, LED, Relay module
- Breadboard, jumper wires, power supply

## 🛠️ Software Stack
- Python 3
- Firebase (Realtime DB, Auth)
- MIT App Inventor (for mobile app)
- GUI (optional - Tkinter/PyQt)
- Linux (Raspbian OS)

## 📲 Mobile App
- Built using MIT App Inventor
- Scans QR for secret key enrollment
- Generates OTP for 2FA
- Shows live sensor data

## ☁️ Cloud Integration (Firebase)
- OTP generation/validation
- Storing fingerprint logs
- Real-time temperature/humidity values

## 📚 Research Paper
You can read the full paper [here](../blob/main/research/IJNRD2311374.pdf).

## 🚀 Getting Started
1. Setup Raspberry Pi with sensors
2. Configure Firebase (guide in `/cloud`)
3. Flash and run the Python code
4. Install APK on Android device
5. Scan QR code, enroll fingerprint
6. Authenticate with OTP and biometric

## 📈 Future Improvements
- Face recognition
- Live video authentication
- Blockchain-based log verification

---

For detailed sections, visit other wiki pages like [Hardware Setup](Hardware-Setup), [Firebase Guide](Firebase-Guide), and [App Design](App-Design).
