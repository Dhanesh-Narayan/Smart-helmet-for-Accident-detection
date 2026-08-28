# Smart Helmet — System Architecture

## 1. Project Objective

The objective of this project is to develop a PCB-based smart helmet capable of detecting potential motorcycle accidents using multiple sensor inputs.

The system should distinguish between normal riding events and probable accidents and should reduce false emergency alerts by analyzing multiple sensor readings together.

If a probable accident is detected, the helmet will warn the rider and provide a short cancellation window. If the rider does not respond, the system will obtain the rider's location and send an emergency alert to a predefined contact.

## 2. Main Functions

1. Detect whether the helmet is being worn.
2. Continuously monitor helmet movement.
3. Detect potentially severe impacts or falls.
4. Analyze multiple sensor readings together.
5. Determine whether the event is probably an accident.
6. Warn the rider.
7. Provide approximately 10–20 seconds for cancellation.
8. If not cancelled:
   - Obtain GPS location.
   - Send an emergency alert.
9. Log the event for later analysis.

## 3. High-Level Architecture

Helmet Detection
        |
        v
Motion / Impact Sensors
        |
        v
Microcontroller
        |
        v
Accident Detection Algorithm
        |
   +----+----+
   |         |
Normal    Probable Accident
   |         |
Continue   Warning
             |
       Cancellation Window
          /        \
       Cancel      No Response
         |             |
      Resume        GPS Location
                       |
                       v
                Emergency Alert
                       |
                       v
                  Event Log

## 4. Main Subsystems

### Sensors
- Accelerometer
- Gyroscope
- Helmet-worn detection sensor

### Processing
- Microcontroller
- Accident detection algorithm

### Communication
- GPS receiver
- Cellular / wireless communication module

### User Interface
- Buzzer
- LED
- Cancel button

### Power
- Battery
- Voltage regulation
- Charging/protection circuitry

## 5. Main Novelty

The system will not rely only on a single acceleration threshold.

Instead, multiple sensor signals and post-impact behaviour will be analyzed together to reduce false accident detections.

The system will also provide:
- Rider cancellation window
- Automatic location acquisition
- Emergency notification
- Event logging for later analysis and algorithm improvement