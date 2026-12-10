# Bitumen-Buddy
# Pothole Detection and Repair Using Recycled Plastic Waste

## Overview

An automated robotic system designed to detect potholes, estimate their volume, and fill them with an eco-friendly repair material made using recycled plastic waste.

The project integrates computer vision, depth sensing, robotics, and sustainable material development to create an end-to-end pothole detection and repair solution.

## Key Features

- **Pothole Detection:** YOLOv8-based detection trained on an annotated pothole dataset.
- **Volume Estimation:** Depth mapping using a Time-of-Flight (ToF) camera to estimate pothole volume by comparing the road surface with a calibrated reference plane.
- **Manual Filling:** Estimates the required filling time according to the volume estimated and the area of dispensing the filling material , then manuale remote based system is deployed to open the lid of filling material for the estimated time.
- **Sustainable Repair Material:** Uses aggregates coated with recycled LDPE plastic and bitumen emulsion.

## System Workflow

1. ESP32-CAM captures road images and transmits them wirelessly.
2. YOLOv8 detects potholes in the captured images.
3. A ToF camera captures depth information to estimate pothole volume.
4. The estimated volume determines the time for which the lid of the filling material should be open.
5. The robot dispenses the material to fill the detected pothole.

## Hardware & Technologies

| Category | Components / Technologies |
|---|---|
| Camera | ESP32-CAM |
| Depth Sensing | Time-of-Flight (ToF) Camera |
| Detection | YOLOv8 |
| Programming | Python, C++ |
| Computer Vision | OpenCV, NumPy |
| Dataset | Roboflow |
| Mechanical System | Mobile robotic platform and material dispensing mechanism |
| Repair Material | Recycled LDPE, aggregates, bitumen emulsion |

## Sustainable Repair Material

Three plastic types (PET, PVC, and LDPE) were experimentally compared, with LDPE selected for its superior bonding properties.

- Aggregates were heated to 170°C and coated with shredded LDPE.
- Bitumen emulsion compositions of 10%, 15%, and 20% were tested.
- The 20% bitumen mixture provided the best strength and settling characteristics.
- Field testing demonstrated settling within approximately 10 minutes.

## Demonstration

### Pothole Detection
*Detection results using YOLOv8.*

### Automated Pothole Filling
*Robot dispensing repair material according to estimated pothole volume.*

### Before and After Repair
*Field demonstration of pothole filling.*

## Applications

- Automated road inspection and maintenance.
- Smart infrastructure monitoring.
- Sustainable pothole repair.
- Robotic road maintenance systems.

## Acknowledgements

Design Practicum, IIT Mandi (IC-202P), Group 6.

