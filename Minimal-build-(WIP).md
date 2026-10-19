# Bare‑Minimum HBG3 Build (WiFi + Bluetooth Only)

This is the simplest possible HBG3 configuration.  
It provides **WiFi/Bluetooth** and **GPS/LAN** (via Android App) connectivity to any Celestron mount with an AUX port.
No dew heater, no focus motor, no OLED, no relay, no WiiChuck; just the essentials.

---

## 1. Required Hardware

### Core Components
- **ESP32 DevKit‑v1** (30‑pin recommended)
- **HBG3 PCB** 
- **5V buck converter** (to power the ESP32 from AUX 12V)
- **RJ12 6P6C jack** (90° recommended)
- **Reversed RJ12 cable** (flat cable, *not* straight‑through)

### Optional but Helpful
- Small enclosure or heat‑shrink
- Pin headers (for future expansion)

---

## 2. What This Minimal Build Provides

### ✔ WiFi (Direct & Access Point)
- Works with **SkyPortal**, **SkySafari**, **CPWI**
- Broadcasts the standard “Celestron WiFi”‑compatible SSID
- Direct mode (SoftAP) is the simplest for first‑time use

### ✔ Bluetooth
- ESP32: Bluetooth Classic  
- Works with:
  - SkyPortal (via BT Bridge app)
  - SkySafari
  - CPWI (Bluetooth → virtual COM port)

### ✔ OTA Firmware Updates
- Update firmware over WiFi
- No need to reflash via USB after initial install

---

## 3. Wiring Summary

### AUX → PCB → Buck → ESP32
- AUX port provides **12V**
- Buck converter outputs **5V** to ESP32 **5V pin**

---

## 4. Flashing & First‑Time Setup

### Step 1 — Flash ESP32
Use the unofficial "foot in the door" web flasher:  
**https://mraanderson.github.io/HBG3**

### Step 2 — Test ESP32 Alone
- Power ESP32 via USB
- **Single blue flash** → firmware running
- Scan for WiFi SSID (Direct mode)

### Step 3 — Connect to Mount
- Plug HBG3 into AUX **before powering the mount**
- Power mount
- **Three blue flashes** → AUX bus OK

---

## 5. Using the Minimal HBG3

### WiFi (Direct Mode)
1. 

### WiFi (Access Point Mode)
1. 

### Bluetooth
- Pair Android device with HBG3
- Use BT Bridge app for SkyPortal/SkySafari

### USB (Mount‑USB)
1. 
