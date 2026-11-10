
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


## Problem Definition 1.1
Design and develop a **compact, lightweight, durable, and water-resistant** floor cleaning bot that:
- A fully automated floor cleaning bot which  removes the dirt and dust, cleans the floor without any manual labor
                                                    Or human intervention , its function is to move in all directions to mop the floor and dispense water for efficient cleaning
.                                                   The bot cleans 10m2 of area within 30 minutes .The DC motor has a voltage of 12V and power of 24W  . It is purpose is to
                                                    Minimize human effort and it achieves this goal by automatically changing its movement / direction when it detects an
                                                   Obstacle  . As it should be easy to use the bot does not weigh more than 2kg has a height of 8 cm and a diameter of 30cm.

---

## Problem Definition 1.2
An **autonomous floor cleaning bot** which:
- Design and develop a compact , lightweight, durable and water resistant floor cleaning bot that cleans on all surfaces automatically without much human intervention, it saves a lot of time effort , opperates with minimal noise and  has provision to overcome obstacles. It is also environment friendly as it uses solar enrgy 

## Problem Definition 1.3
A floor cleaning bot weighing  2.5kg so that it can easily be lifted , having a height of 7 to 8cm toclean under confined places , to make cleaning noise free  the noise level of DC motor is 40dB and buzers sound should be 50dB . For collecting the dust the suction pipe inlet has an inner diameter of 25mm. The cleaning tools like the microfibre cloth having an area of 150 cm2 , the rotating brush has a diameter of 5cm the brushes used or cleaning are 12cm long for efficient cleaning .  The wheels attached have a diameter of 60mm Solar pannel which is installed to charge the battery covers an area of 300 cm2.apart from buzer a bright LED can also  be used for alerting the user having 2 V voltage and brightness of 1000mcd . The brush motor has current of 2A. The waste now is collected through a pipe and stored in a bin of height 3.5cmand 0.72ml of capacity . the bot can efficiently clean 10m2 of area within 30 minutes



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

# Ecovacs Deebot X2 Omni Inspired D-Shape Robot Chassis Code
# Author: Alfan Ani
# Repository: Custom-D-Shape-Floor-Cleaning-Robot

"""
Project Overview:
A professional-grade, 3D-printable D-shaped robot chassis inspired by the Ecovacs Deebot X2 Omni, 
designed for Bambu Lab H2S AMS Combo (320x300x320 mm build volume)[cite: 7].

Reference Product Image:
![Ecovacs Deebot X2 Omni Setup](https://i.imgur.com/example_deebot_x2_omni.jpg)
*(Referencing uploaded conversation image for exact visual proportions)*[cite: 9]

Dimensions:
- Width: 280 mm
- Length: 300 mm
- Height: 90 mm
- Wall Thickness: 3 mm
"""

import math

class RobotChassisConfig:
    WIDTH = 280  # mm
    LENGTH = 300 # mm
    HEIGHT = 90  # mm
    WALL_THICKNESS = 3 # mm
    
    # Component Cutouts & Coordinates
    # Front Ultrasonic Sensors (HC-SR04)
    SENSOR_WIDTH = 46
    SENSOR_HEIGHT = 21
    
    # Sweeper Roller Brush Slot
    ROLLER_SLOT_WIDTH = 105
    ROLLER_SLOT_HEIGHT = 28
    
    # Drive Wheels (BO Motors)
    WHEEL_DIAMETER = 65
    SLOT_WIDTH = 25
    SLOT_HEIGHT = 70
    
    # Wet Mop & Water Tank
    WATER_TANK_CAPACITY_ML = 250
    MOP_SHAFT_DIAMETER = 8

def print_specs():
    print("Initializing D-Shape Robot Chassis Generator...")
    print(f"Chassis Dimensions: {RobotChassisConfig.WIDTH}mm W x {RobotChassisConfig.LENGTH}mm L x {RobotChassisConfig.HEIGHT}mm H")
    print("All component cutout parameters loaded successfully.")

if __name__ == "__main__":
    print_specs()
