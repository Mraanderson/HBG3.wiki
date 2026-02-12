# HomeBrew Gen3 (HBG3)
**Advanced AUX‑Bus Accessory for Celestron Telescope Mounts**

The **HomeBrew Gen3 (HBG3)** is a third‑generation, feature‑rich accessory for Celestron computerized telescope mounts. It connects directly to the AUX bus and provides WiFi, Bluetooth, USB, GPS, OLED display support, dew heater control, focus motor emulation, and more — all powered directly from the mount.

This design is the result of several years of experimentation and refinement, offering electrical safety and compatibility that often exceeds Celestron’s own accessories.  

---

## 📱 Android Apps

### **HomeBrew BT Bridge**
A companion Android app that establishes a Bluetooth Classic connection between HBG3 and SkyPortal/SkySafari.

- Currently in **closed testing**

### **Celestron WiFi Config**
An Android app for configuring WiFi SSID/passkey settings on HBG3 and newer Celestron WiFi accessories.

- Also in **closed testing** 

---

## 🧩 What Is the HBG3?

The HBG3 is built around:

- A **custom PCB** (factory‑assembled SMD components)
- A **30‑pin ESP32 DevKit‑v1**
- A set of switches, connectors, and optional modules


It uses **active 5V TTL drive with current‑limiting resistors**, ensuring safe AUX‑bus operation — even safer than some official Celestron hardware.  

It works with **any Celestron mount with an AUX port**, including older models like the NexStar GPS.

The project is fully DIY‑friendly, with open schematics, firmware, and optional kits.

---

## 🌐 Connectivity Features

### **WiFi (802.11n 2.4GHz)**
Compatible with:
- CPWI  
- SkyPortal  
- SkySafari+ / Pro  

A hardware switch selects:
- **Direct Connect (SoftAP / Server)**  
- **Access Point (Client)**  

### **Bluetooth Classic (Android only)**
- Works with SkyPortal/SkySafari via the BT Bridge app  
- Appears to apps as “Celestron WiFi (Access Point mode)”  
- More reliable than WiFi in many cases  
- CPWI on Windows can connect via Bluetooth as a virtual serial port  

### **Direct USB (MUSB / PC‑Port)**
- Provides a wired, interference‑free connection  
- Requires Silicon Labs CP210x drivers  
- Selected via hardware switch  

> **Note:** Celestron Firmware Manager (CFM) is *not supported* when an HBG3 is attached.  


---

## 🔧 Additional Capabilities

The HBG3 includes a wide range of optional features:

- **GPS (“SkySync”)**
- **Nunchuck thumbstick interface**
- **OLED display**
- **Smart 2× Dew Heater controller**
- **Focus motor emulation & control**
- **Wireless bridging**
- **Standalone focus motor controller**
- **Mount simulator**
- **Workarounds for Celestron firmware bugs**

If your mount already has built‑in GPS, see the original page for compatibility notes.  


---

## 🛒 Where to Get One

The HBG3 is a **DIY project**, and all source code and schematics are freely available.

PCBs, kits, and assembled units are available via email:

- **UK distributors:** `hbg3@pobox.com`  
- **Canada only:** Mark Lord (`mlord@pobox.com`)

Please include your location when emailing.  


---

## 🛠 Assembly Instructions

- Updated pictorial assembly guide (latest PCB, OLED, GPS)
- Additional pictorial for **HBG3‑Relay**
- Updated parts list available on the original page  

---

## 🎛 Understanding the Switches

### **Blue Switch (Left)**
- **Down:** Normal operation  
- **Up:** Mount‑USB (MUSB) mode  
  - Disables WiFi, Bluetooth, and USB Serial/Debug  
  - Windows may require a workaround (see original page)

### **Red Switch (Right)**
Selects WiFi mode:
- **Down:** Direct Connect (SoftAP / Server)  
- **Up:** Access Point (Client)  


---

## 🔄 Firmware Installation & Updates

## 🔌 Web‑Based Firmware Flasher

A convenient **browser‑based firmware installer** is available for HBG3 devices.  
It runs entirely in your browser, requires no software installation, and works on Windows, macOS, Linux, and ChromeOS.

👉 **Launch the Web Flasher:**  
https://mraanderson.github.io/HBG3/

---

### 🧰 What You Need

- A **USB‑C or Micro‑USB cable** (depending on your ESP32 module)
- A Chromium‑based browser:
  - Chrome
  - Edge
  - Brave
  - Opera
- An HBG3 device with the **blue switch DOWN** (normal mode)

> **Note:** Safari and Firefox do not support WebSerial.

---

### 🚀 Flashing Your HBG3

1. Open the Web Flasher page  
2. Click **Connect**  
3. Select your ESP32 device from the port list  
4. Choose the firmware version you want to install  
5. Click **Flash**  
6. Wait for the progress bar to complete  
7. Your HBG3 will reboot automatically

If the flash fails early, simply retry — no harm done.

---

### 🧭 After Flashing

Once the device reboots:

- WiFi mode will follow the **red switch** position  
- Bluetooth and USB Serial will be active (unless in MUSB mode)  
- If the firmware supports OTA, you can update future versions directly from the device menu

---

### 🛟 Troubleshooting

- If no ports appear, ensure:
  - The cable supports **data**, not just charging  
  - The CP210x driver is installed (Windows only)  
- If flashing stalls:
  - Unplug and reconnect the device  
  - Close any other apps using the serial port (Arduino IDE, PlatformIO, etc.)

---

### 📦 About the Web Flasher

This installer is designed to be:

- **Safe** — writes only to the ESP32 flash  
- **Portable** — no drivers needed on macOS/Linux  
- **Up‑to‑date** — firmware versions are pulled directly from the repository  
- **Beginner‑friendly** — ideal for users who don’t want to install toolchains

Advanced users can still build firmware manually using the instructions on the https://rtr.ca/hbg3/ site.


---

## 📸 Example: Standalone Focus Motor Controller

The HBG3 can operate as a standalone focus motor controller with:
- 12V feed‑through power  
- Red Nunchuck interface  

(See original page for image and wiring details.)  


---

## 📚 Additional Resources

- CloudyNights development thread  
- Firmware version history  
- WiFi configuration instructions  
- Android sideloading instructions  

All links are available on the original page:  
https://rtr.ca/hbg3  


---

## 🧾 License & Source Code

The HBG3 firmware and hardware design are **open source**.  
Source code is included in the build packages linked above.  

