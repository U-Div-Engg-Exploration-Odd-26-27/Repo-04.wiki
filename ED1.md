
# Floor Cleaning Bot – ROLEPLAY

| S.No. | Question / Issue | Answers | Objective | Function | Constraint |
|-------|------------------|---------|-----------|----------|------------|
| 1 | What is the main difficulty we face while cleaning the floor? | Cleaning the floor takes a lot of time, effort and human labor | Cleaning manually consumes a lot of time and strength | Automatically clean the floor | The bot should clean 10 m² of area within 30 minutes |
| 2 | How will the bot know that there is an obstacle? | The bot uses an ultrasonic sensor to detect obstacles | Prevent collision | Detect obstacle |  |
| 3 | What if bot slips on the floor having water? | Usage of anti-slip wheel coating or rubberised high-grip wheels | The bot should work/clean on wet surfaces | To locomote stably and smoothly | Wheel diameter should be 60 mm |
| 4 | What problems could occur while using a floor-cleaning machine at home? | It should not damage furniture, walls or the floor when moving around the house | Ensure safe operation in household environments | Navigate around obstacles |  |
| 5 | How should the machine handle different types of floor surfaces? | It works on all types of surfaces because of the use of soft bristles, microfibre cloth | Ensure effective cleaning on common floor surfaces | To clean on different floor surfaces | Microfibre cloth 15×10 cm, thickness 2 mm; Rotating brush diameter 5 cm, length 12 cm |
| 6 | What should happen when the machine's dirt container becomes full? | Pre-installed waste collection tray/bin or suction inlet carries the waste | Make dirt collection easy to manage | To store the waste | Bin height 4 cm, 0.72 L capacity; suction inlet pipe inner diameter 25 mm |
| 7 | Will the machine create a lot of noise while cleaning? | Minimal noise using specific motors and soft bristles | Make cleaning noise-free | Operate with components that reduce sound | DC motor noise ≤ 40 dB per motor |
| 8 | What should the machine do when it encounters an obstacle? | Notify user with beep, buzzer, flashing light and change path | Ability to prevent collisions | Notify user, detect and avoid obstacles | LED voltage 2–3.3 V, brightness 1000 mcd; buzzer ≤ 50 dB, height 6 mm |
| 9 | Would you want the machine to clean under furniture? | Yes, slim enough to reach under beds, sofas, tables | Make bot compact and easy to clean | Clean under confined spaces | Bot height 7–8 cm, diameter 30 cm |
| 10 | What is the body of the bot made of? | Aluminium alloys, resistant plastics | Make bot durable and wear resistant |  | Cleaning performance should meet required level |
| 11 | Can the machine be lifted if I need to move it? | Yes, lightweight and easy to carry | Lightweight construction |  | Bot weight 2–2.5 kg |
| 12 | Batteries discharge overtime which might lower performance | Use solar power or rechargeable battery | Solar energy is environmentally preferable |  | Solar panel area 300 cm² |
| 13 | What happens if a cable gets stuck in the rotating brush? | Shunt resistor detects current increase and prevents overheating | Prevent damage to brush motor |  | Brush motor current ≤ 2 A |
| 14 | Contact with water might damage components | Waterproof cable connections, isolating electronic parts | Protect electronics from water damage |  |  |
| 15 | How will the robot clean automatically? | Vacuum suction for dust, brushes for dirt | Provision to clean through different methods | Usage of suction pipes | Suction pipe inner diameter 25 mm |
| 16 | What should be the operating voltage and current of the DC motor? | Efficient motor operation | Drive the cleaning mechanism |  | DC motor voltage 12 V, current 2 A |
| 17 | What would you expect from a machine that helps you clean the floor? | Clean dust, dirt, debris properly without manual work | Clean automatically yet efficiently | Remove all types of dirt |  
|18  |Will the bot be expensive?|No it will be affordable and budget friendly | |To make the bot cost effective |The bot is priced between 3000 to 5000








# Problem Definition


A  lightweight floor cleaning bot that automatically moves  and cleans the dust , detects obstacle .Its goal is to minimize manual labor . An affordable bot which weighs just 2.5 to 3 kgs and is cost efficient



## Problem Definition

A **fully automated D-shaped floor cleaning bot** that:
- Removes dirt and dust and cleans the floor without any manual labor or human intervention.
- Moves in all directions to mop the floor and dispense water for efficient cleaning.
- Cleans an area of **10 m² within 30 minutes**.
- Minimizes human effort by automatically notifying the user when an obstacle is detected.
- Has a total weight of **2 kg**.

## Problem Definition 1.1

Design and develop a **compact, lightweight, durable, and water-resistant** floor cleaning bot that:
- Cleans all types of surfaces automatically with minimal human intervention.
- Saves time and reduces human effort.
- Operates with minimal noise.
- Has provision to detect and overcome obstacles.
- Reaches confined spaces due to its slim body design.

## Problem Definition 1.2

An **autonomous floor cleaning bot** that:
- Moves smoothly across the floor and navigates around obstacles.
- Alerts the user through a beep sound if collisions take place.
- Moves across different types of surfaces.
- Cleans different types of debris with the help of a rotating mop.
- Reaches confined and difficult-to-access areas for efficient cleaning.

## Problem Definition 1.3

A **D-shaped floor cleaning bot** designed with the following specifications:
- **Weight:** 2.5 kg, making it easy to lift and carry.
- **Dimensions:** 300 mm × 289 mm × 295 mm, allowing it to clean under confined spaces.
- **DC Motor Noise Level:** 40 dB for quieter operation.
- **Buzzer Sound Level:** 50 dB for user alerts.
- **Microfibre Cloth Area:** 683 cm² for efficient cleaning.
- **Wheel Diameter:** 65 mm for smooth movement.
- **LED Indicator:** 2 V voltage and 1000 mcd brightness for alerting the user.
- **Cleaning Capacity:** Efficiently cleans an area of **10 m² within 30 minutes**.




# Pertinent Information

## 1. Eureka Forbes
- **Cost:** ₹12,999 – ₹76,499  
- **Dimensions:** 35 cm × 35 cm × 10 cm  
- **Specifications:**  
  - 20,000 Pa suction  
  - Wet mopping  
  - LiDAR-based mapping  
  - App and voice control  
  - Up to 4 hrs of cleaning  
  - 3200 mAh rechargeable lithium-ion battery  
- **Features:**  
  - Mobile app controlled  
  - Obstacle detection and avoidance  
  - Dust and water tanks for separate waste collection and mopping  
  - Movement via GYRO 2.0  

---

## 2. Xiaomi Robot Vacuum X10
- **Cost:** ₹23,000  
- **Dimensions:** 35.3 cm × 35.0 cm × 9.88 cm  
- **Specifications:**  
  - 45 W rated power  
  - 5200 mAh battery  
  - 3.3 kg robot weight  
  - 14.4 V rated voltage  
  - 200 mL water tank  
  - 4000 Pa suction power  
  - 4 hrs of cleaning time  
- **Features:**  
  - Vacuuming + wet mopping  
  - 360° LiDAR mapping  
  - Obstacle sensors  
  - Wi-Fi / Bluetooth connectivity  
  - Automatic dust collection  

---

## 3. Dreame
- **Cost:** ₹19,999  
- **Dimensions:** 35 cm × 35 cm × 9.62 cm  
- **Specifications:**  
  - 13,000 Pa suction  
  - 5200 mAh battery  
  - 3.28 kg weight  
  - 570 mL dust box  
  - 235 mL water tank  
- **Features:**  
  - LiDAR obstacle avoidance  
  - Smart mapping  
  - Vacuum + mopping  
  - Rubber brush  
  - Automatic charging  
  - 20 mm obstacle crossing  



# 4. Ecovacs Deebot X2 Omni

<p align="center">
</p>
<img width="1080" height="1072" alt="WhatsApp Image 2026-11-10 at 12 42 57" src="https://github.com/user-attachments/assets/66230b83-db1c-4c24-9c0a-f803fc2ac6c6" />

## Product Specifications

| Specification | Details |
|:---|:---|
| **Model** | Ecovacs Deebot X2 Omni |
| **Cost** | $1,499.99 |
| **Dimensions (L × W × H)** | 350 × 353 × 95 mm |
| **Profile** | Square/D-shaped hybrid design |
| **Navigation** | Built-in flush LiDAR navigation |
| **Obstacle Avoidance** | AIVI 3D AI obstacle avoidance |
| **Dry Cleaning** | Vacuum cleaning system |
| **Wet Cleaning** | Dual rotating mopping pads |
| **Connectivity** | Wi-Fi / Bluetooth |

## Key Features

- **Edge Cleaning:** Square/D-shaped hybrid profile designed for improved edge and corner cleaning.
- **LiDAR Navigation:** Built-in flush LiDAR system for intelligent navigation.
- **AI Obstacle Avoidance:** AIVI 3D AI technology for obstacle detection and avoidance.
- **Dual Mopping System:** Two rotating mopping pads for wet floor cleaning.
- **Smart Connectivity:** Wi-Fi and Bluetooth connectivity with smartphone app control.

---

