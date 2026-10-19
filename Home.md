# HBG3 – HomeBrew Gen3 Accessory for Celestron Mounts
*Based on the October 2023 “g” revision PCB*  
Community wiki compiled from Mark Lord’s documentation and CloudyNights posts.  
This is **not** the official site.

---

## 1. Overview

The **HomeBrew Gen3 (HBG3)** is an ESP32‑based accessory that connects to the **Celestron AUX bus**, replacing multiple official accessories with a single compact module. It provides:

- WiFi (Direct & Access Point modes)
- Bluetooth Classic / BLE
- USB (Mount‑USB)
- Optional GPS receiver
- OLED display + button interface
- Dew heater controller emulation
- Focus motor emulation
- AUX relay support
- Nunchuck controller input
- OTA firmware updates
- AUX bus diagnostics

All features are firmware‑controlled and can be enabled or disabled depending on your hardware build.

---

## 2. Hardware Requirements

### Essential
- ESP32 DevKit‑v1 (or ESP32‑S3)
- HBG3 PCB (October 2023 “g” revision)
- 90° RJ12 6P6C connector
- 5V buck converter
- Two 2‑position switches (WiFi mode, MUSB mode)
- GPIO pin headers
- Reversed RJ12 cable (flat, 6P6C)

### Optional
- 0.96" white OLED display (with red film)
- OLED momentary button (or use ESP32 BOOT)
- GPS module (Beitian BE‑180 recommended)
- Wii Nunchuck port
- Dew heater hardware (SHT3x sensor)
- Stepper motor for focus emulation
- 3D‑printed enclosure

---

## 3. Flashing & Firmware Updates

### Initial Flash (Web Installer)
Use the browser‑based flasher:  
**https://mraanderson.github.io/HBG3**

### OTA Updates (Recommended)
- Connect HBG3 to WiFi with internet access  
- Use OLED → “Update” screen → long press  
- Or via Telnet:  
   ota_update


### Testing Firmware
  ota_update /hbg3/testing.bin
  ota_update /hbg3/aio-testing.bin


---

## 4. Test the Flash

Before soldering into a fixed unit:

- Power on ESP32 board alone
- **Single blue flash** → firmware running  
- **Three blue flashes** → connected to mount  
- Scan for WiFi SSID or Bluetooth broadcast  
- Default behaviour (no switches installed):
  - MUSB = OFF
  - WiFi = Direct (AP mode)

---

## 5. Switches, Buttons & LEDs

### Blue Switch – MUSB Mode
- **Up (ON):** Mount‑USB mode  
  - WiFi + Bluetooth disabled (RF‑kill)
- **Down (OFF):** Normal mode  
  - USB available for Telnet / PC apps

### Red Switch – WiFi Mode
- **Up:** Access Point (Client mode)  
- **Down:** Direct WiFi (SoftAP)

### OLED / BOOT Button
Cycles screens:
- WiFi info  
- GPS info  
- OTA update  
- QR code  
- Blank screen

### LEDs
- **Red LED:** Power  
- **Blue LED:**  
  - Single flash = firmware running  
  - Triple flash = AUX bus connection OK  
  - Long ON = focus preset saved

---

## 6. Connectivity

### WiFi (802.11n 2.4GHz)
Compatible with:
- CPWI  
- SkyPortal  
- SkySafari+ / Pro  

Modes:
- **Direct Connect (SoftAP)**  
- **Access Point (Client)**

### Bluetooth
- ESP32: Bluetooth Classic  
- ESP32‑S3: BLE  
- Works with CPWI, SkyPortal, SkySafari (via BT Bridge app)

### USB (Mount‑USB)
- Wired connection for CPWI  
- Requires CP210x drivers  
- Selected via Blue switch

### Ethernet (HBG4 / AIO only)
- Disables WiFi advertising when active

---

## 7. Additional Features

### GPS / SkySync Emulation
- Optional BE‑180 module  
- Auto‑detect, NMEA parsing  
- Provides time/date/location to mount  
- Supports FakeGPS via Telnet:
    fakegps 50.002345 -2.212345


### Nunchuck Controller
- Slew (variable speed)  
- Focus control  
- Special “focus‑only” mode  
- Preset buttons (Z/C)

### Dew Heater Controller
- Emulates Celestron 2× controller  
- Supports SHT3x sensor  
- Auto / manual PWM  
- Thermistor inputs

### Focus Motor Emulation
- Stepper motor support  
- Calibration + extended range  
- Standalone mode available

### AUX Relay Mode
- Bridges two AUX buses  
- Packet routing, loopback detection  
- Busy‑line handling

### Diagnostics
- AUX packet tracing  
- Raw AUX mode  
- Routing table  
- “Three blue blinks” self‑test  
- Telnet debug console (port 3000)

---

## 8. Using the HBG3

### Connection
- Always connect to AUX **before powering the mount**  
- Use reversed RJ12 cable  
- If using 4‑wire RJ11, power HBG3 via USB

### Confirmed Applications
- CPWI (USB or WiFi)  
- SkyPortal  
- SkySafari  
- StarSense app  
- Stellarium+  
- Android Bluetooth (via BT Bridge app)

---

## 9. Telnet & Serial Console

### Telnet
- Direct mode IP: **1.2.3.4**  
- Port: **3000**  
- Works in both WiFi modes  
- Recommended apps: JuiceSSH, Fing, Network Analyzer

### Serial Console
- 115200 baud  
- Arduino IDE or serial.huhn.me

### Useful Commands
- `help`  
- `get all`  
- `ota_update`  
- `load defaults` → `save`  
- `G` (GPS NMEA)  
- `n` (Nunchuck debug)  
- `v` (verbose AUX tracing)

---

## 10. Hardware Variants

| Variant | Description |
|--------|-------------|
| HBG3 | Standard ESP32 build |
| HBG3‑Relay | AUX relay hardware |
| HBG4 | ESP32‑S3 + optional Ethernet |
| AIO | All‑in‑one board with Ethernet + dew control |
| Original WiFi+BT+GPS | Legacy mode |
| Coolick PCB | Alternative layout |

---

## 11. Important Notes

- **CFM / MCUpdate / HCUpdate are NOT supported**  
(Risk of bricking — firmware actively blocks them)
- Some features require specific hardware (GPS, SHT3x, stepper, OLED)
- ESP32 vs ESP32‑S3 Bluetooth modes differ
- Ethernet and Focus Motor share pins on some builds

---

## 12. What the HBG3 Can Replace

With optional hardware, HBG3/HBG4 can emulate:

- SkyPortal WiFi  
- SkySync GPS  
- Smart Dew Heater Controller  
- Celestron Focus Motor  
- StarSense AutoAlign (testing)  
- StarSense AutoGuider (testing)

“All in one device.”

---

## 13. Basic Build Checklist

**Essential:** ESP32, PCB, RJ12, buck converter, switches, OLED, reversed cable  
**Optional:** GPS, Nunchuck port, OLED button, enclosure

---

## 14. Wii Nunchuck Notes

- Slew + focus control  
- Focus‑only mode  
- Preset buttons  
- Cheap clones often work better than official units

---

## 15. FakeGPS Notes

- Use decimal degrees  
- Negative for W/S  
- OLED shows fewer digits than stored  
- `get all` shows internal variables

---

## 16. Display Toggle

- BOOT button cycles screens  
- Momentary switch between D4 & GND also supported  
- Screens: WiFi → GPS → OTA → QR → Blank
