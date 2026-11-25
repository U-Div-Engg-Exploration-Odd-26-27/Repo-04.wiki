# Autonomous Floor Mopping Robot (ESP32)

An ESP32-based autonomous floor cleaning and mopping robot equipped with obstacle avoidance, active water dispensing, and motorized scrubbing.

## 📋 Bill of Materials (BOM)

| S.No | Component | Specifications | Qty | Est. Cost (INR) |
| :--- | :--- | :--- | :---: | :---: |
| 1 | **ESP32** | DevKit V1, 3.3V Logic | 1 | ₹450 |
| 2 | **Water Pump** | 12V DC, 2–3 L/min flow rate | 1 | ₹200 |
| 3 | **Li-Ion Battery** | 7.4V (2S), 2000–2600 mAh (68×37×19 mm) | 1 | ₹700 |
| 4 | **Caster Wheels** | Omnidirectional, 60–70 mm diameter | 2 | ₹350 |
| 5 | **Ultrasonic Sensors** | HC-SR04, 5V operating voltage | 3 | ₹100 |
| 6 | **Mop Pad** | Microfiber circular pad, 295 mm diameter | 1 | ₹150 |
| 7 | **Mop Shaft** | 6 mm diameter coupling shaft | 1 | ₹100 |
| 8 | **Silicone Tubes/Pipes** | 5 mm – 10 mm inner diameter | 2 | ₹50 |
| 9 | **Relay Modules** | 5V, 2-Channel Relay | 3 | ₹80 |
| 10 | **DC Gear Motors** | 12V, 150 RPM (2× Drive, 1× Mop Spinner) | 3 | ₹250 |
| 11 | **Drive Wheels** | 65 mm diameter | 2 | ₹65 |
| 12 | **Buck Converter** | DC-DC Step-Down Module (to 5V) | 1 | - |

## ⚙️ System Architecture & Hardware Notes

* **Locomotion:** 2× 150 RPM DC motors paired with 65 mm drive wheels and 2× omnidirectional caster wheels for zero-radius turning.
* **Scrubbing & Dispensing:** 1× 150 RPM DC motor drives the 295 mm mop head via a 6 mm shaft, while the 12V pump feeds water through 5–10 mm tubing.
* **Obstacle Avoidance:** 3× Ultrasonic sensors mounted at Front, Left, and Right angles for real-time navigation.
* **Power & Switching:** 
  * The **Buck Converter** steps down battery voltage to a regulated **5V** rail to power the ESP32 (`VIN`), ultrasonic sensors, and relay coils.
  * **5V 2-Channel Relays** control direction/switching for the drive motors, mop motor, and water pump.
  * *Voltage Note:* Since a 7.4V (2S) Li-ion battery is used to run 12V motors and a 12V pump, they will operate at roughly ~60% rated speed/flow. *(Optional: Use a 3S 11.1V Li-ion pack or a boost converter if full 12V torque and flow rate are required).*
  * *Logic Level Note:* HC-SR04 `ECHO` pins output 5V; use a simple voltage divider (e.g., 1kΩ + 2kΩ resistors) before connecting to ESP32 3.3V GPIO pins.

## 🚀 Features

- **Autonomous Navigation:** Multi-directional ultrasonic scanning to detect and avoid walls and furniture.
- **Controlled Water Flow:** Relay-switched water pump to dampen the mop without over-wetting the floor.
- **Active Rotary Mopping:** Continuous motorized rotation of the 295 mm microfiber mop pad.

## 📂 Repository Structure

```text
├── firmware/           # ESP32 Arduino / PlatformIO source code
├── schematics/         # Wiring diagrams and pinout configurations
├── cad_models/         # Chassis & mop mount 3D print files (if applicable)
└── README.md           # Project documentation