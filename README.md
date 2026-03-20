🛡️ Project 4FR1D1: Advanced 802.11 Security Framework
4FR1D1_COMMAND_CON_V11 is a specialized firmware developed for the ESP8266 (NodeMCU) platform. It is designed to demonstrate the technical execution of Layer 2 De-authentication and Layer 7 Application Phishing (Evil Twin) attacks for network security auditing and educational purposes.

🚀 Key Features
Multi-Target Deauth Injection: High-speed packet injection to disconnect clients from target Access Points.

Adaptive Evil Twin: Real-time SSID cloning with an automated Captive Portal.

High-Fidelity Victim UI: A professional dark-mode interface featuring a CSS-animated percentage loader to simulate system validation.

Live Handshake Verification: Background validation of submitted credentials against the actual target AP.

Stealth Admin Console: A dedicated "Hacker-style" dashboard for environment scanning and attack management.

🛠️ Installation & Setup
1. Prerequisites
Arduino IDE installed.

ESP8266 Board Support: Add http://arduino.esp8266.com/stable/package_esp8266com_index.json to your Preferences.

2. Flashing the Firmware
Open the .ino file in Arduino IDE.

Go to Tools > Board and select NodeMCU 1.0 (ESP-12E Module).

Set the Upload Speed to 115200.

Connect your NodeMCU via USB and click Upload.

📖 Usage Guide
Access the Console: Connect your device to the Wi-Fi network 4fr1d1_Console_Pro (Password: afridi112233).

Dashboard: Open your browser and navigate to 192.168.4.1/admin.

Scan: Click SCAN_ENVIRONMENT to find nearby networks.

Target: Click the [+] button next to a network to add it to your target list.

Execute:

ACTIVATE MULTI-JAM: Starts the de-authentication attack.

ACTIVATE EVIL-TWIN: Spawns the rogue AP and waits for the victim to enter the WiFi Password.

⚙️ Technical Specifications
Hardware: ESP8266 (NodeMCU / Wemos D1 Mini)

Protocol: 802.11 b/g/n

Language: C++ (Arduino) / HTML5 / CSS3

Security Mode: Promiscuous Mode (Monitor Mode)

⚠️ Ethical Disclosure & Disclaimer
This tool is strictly for educational and authorized security auditing purposes. Unauthorized use against networks without explicit permission is illegal and unethical. The developer assumes no liability for any misuse of this software. Use responsibly.
