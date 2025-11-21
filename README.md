# Private-5G-Powered-Multimodal-Crop-Health-Monitoring-and-Farmer-Support-System

### This project implements a full-stack precision agriculture solution, centered on a Private 5G Standalone (SA) Network built from scratch. By leveraging the ultra-low latency and high bandwidth of 5G, we integrate multimodal data (crop imagery, environmental sensor readings) for real-time crop health monitoring and deliver actionable advice to farmers via a dedicated mobile application.


## ✨ Key Features
1. Private 5G Network Implementation
2. IoT Data Transfer over Private 5G using Raspberry Pi 5.
3. Accessible Farmer Support System (Mobile App)


## 1. Private 5G Network Implementation.
This foundational step requires specialized hardware and configuration.

Hardware Setup: Install the necessary drivers for the USRP B210 Software Defined Radio (SDR) on the host PC.

Core Network (5GC): Install and configure Open5GS on a Linux machine (Ubuntu 22.04 LTS is recommended) to manage the core network functions (AMF, SMF, UPF, HSS, etc.).

Radio Access Network (RAN): Configure srsRAN (specifically the gNB function) to interface with the USRP B210 and connect to the Open5GS core. Ensure PLMN and TAC values are consistent across Open5GS and srsRAN configurations.

UE Configuration: Configure programmable SIM cards and use a 5G-enabled device to attach to the private network broadcast by the USRP.

## 2. IoT Data Transfer over Private 5G using Raspberry Pi 5.
The Raspberry Pi 5 acts as the IoT gateway/UE and sensor hub.

Sensor Integration: Connect soil moisture, temperature, and humidity sensors to the Raspberry Pi 5.

5G Connectivity: Raspberry Pi 5 is connected to the User Equipment (UE) i.e Mobile phone via wifi and that mobile phoen is connected to private 5G setup.

Data Transfer Script: Implement a Python script on the Raspberry Pi 5 to:

1. Read sensor data in real-time.
2. Package the data (e.g., as JSON).
3. Securely transmit the data over the established 5G link to the central MongoDB instance.

## 3. Accessible Farmer Support System (Mobile App).
1. **Real-Time Multimodal Health Diagnostics:** The app enables farmers to upload crop images for instant AI-based disease and pest classification, delivering the diagnosis and relevant information directly to the user.
2. Integrated Field Monitoring: It provides an interactive dashboard displaying real-time environmental data (temperature, humidity, soil moisture) collected by the Raspberry Pi 5 IoT endpoints, allowing farmers to contextualize crop health alerts with immediate field conditions.
