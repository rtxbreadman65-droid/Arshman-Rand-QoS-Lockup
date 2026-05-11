# Network-Resilience-Research-PoC 🌐

A Python-based research tool designed to analyze the stress-handling capabilities of SOHO wireless networking hardware.

## 🔬 Project Overview
This project investigates how specific wireless firmware implementations manage high-frequency QoS (Quality of Service) Null frames. The goal is to study resource allocation and state-table management in consumer-grade routers under heavy frame-load conditions.

### 🧪 Research Focus:
- **State Management:** Observation of how routers handle unique MAC address entries.
- **Scheduler Analysis:** Testing the response time of packet prioritization logic.
- **Hardware Stability:** Auditing the limits of SOHO hardware during high-frequency signaling.

## 🛠️ Setup & Usage

### 1. Requirements
```bash
pip install scapy netaddr

## 🛠️ Prerequisites & Setup
Before running the script, ensure you have a wireless adapter that supports **Monitor Mode** and **Packet Injection**.

# Step A: Start monitor mode
sudo airmon-ng start wlan0

# Step B: Scan for target BSSID and Channel
sudo airodump-ng wlan0mon

# Step C: Lock interface to the target channel (Example: Channel 6)
sudo iwconfig wlan0mon channel 6

# Step D: Run the Exploit
sudo python3 QoS.py
