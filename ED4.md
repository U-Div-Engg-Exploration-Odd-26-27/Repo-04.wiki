# Activity 2.1 : Functional Clustering  
## Functional Tree (Floor Cleaning Bot)

### 1. Clean the Floor
- Store / collect the waste  
- Remove the dirt  
- Clean / access under confined spaces  

### 2. Sense and Monitor
- Alert user when obstacle is detected  
- Alert user when bin is full  

### 3. Supply Operating Power
- Source of energy  

### 4. Operate the Bot
- Stop / Start the machine  
- Movement of the bot  
- Generate mechanical motion  

### 5. Safety
- Enclose components  
- Prevent collisions  
- Portable / compact machine  

---

# Activity 2.2 : Subsystem List

| SL. No. | Subsystem        |
|---------|------------------|
| 1       | Clean the floor  |
| 2       | Operate the bot  |
| 3       | Sense and monitor|



# Activity 3 : Interaction Details

## Subsystem 1 (Clean the floor)
| Interaction Type | Subsystem 2 (Operate the bot) | Subsystem 3 (Sense and monitor) |
|------------------|-------------------------------|---------------------------------|
| Spatial          | YES                           | YES                             |
| Data             | NO                            | YES                             |
| Material         | YES                           | NO                              |

**Interaction Details**  
- Clean & Operate: Dirt is collected (material) and cleaning happens as the bot moves (spatial).  
- Clean & Sense: Waste level can be detected (data) and collected waste physically fills the bin (material).  

---

## Subsystem 2 (Operate the bot)
| Interaction Type | Subsystem 1 (Clean the floor) | Subsystem 3 (Sense and monitor) |
|------------------|-------------------------------|---------------------------------|
| Spatial          | YES                           | YES                             |
| Data             | NO                            | YES                             |
| Material         | YES                           | NO                              |

**Interaction Details**  
- Operate & Clean: Movement physically enables the cleaning system (material) and positions it over the floor (spatial).  
- Operate & Sense: Sensor information controls movement (data) and sensors/motors are integrated within the bot.  

---

## Subsystem 3 (Sense and monitor)
| Interaction Type | Subsystem 1 (Clean the floor) | Subsystem 2 (Operate the bot) |
|------------------|-------------------------------|-------------------------------|
| Spatial          | YES                           | YES                           |
| Data             | YES                           | YES                           |
| Material         | NO                            | YES                           |

**Interaction Details**  
- Sense & Clean: Waste physically fills the bin and its level can be detected.  
- Sense & Operate: Obstacle/sensor information affects movement, while both are physically integrated into the bot.  

