# Smart Helmet — Requirements

## Functional Requirements

### FR1 — Helmet Detection
The system should determine whether the helmet is being worn.

### FR2 — Continuous Monitoring
When the helmet is being worn, the system should continuously monitor motion.

### FR3 — Impact Detection
The system should detect sudden and potentially severe changes in acceleration and/or rotation.

### FR4 — Multi-Sensor Analysis
The system should analyze multiple sensor readings instead of relying on a single sensor threshold.

### FR5 — Accident Decision
The system should classify an event as normal or potentially accidental.

### FR6 — Rider Warning
A probable accident should activate an audible/visual warning.

### FR7 — Cancellation
The rider should have approximately 10–20 seconds to cancel the emergency sequence.

### FR8 — Location
If the rider does not cancel the warning, the system should obtain GPS location.

### FR9 — Emergency Notification
The system should send an emergency notification containing the accident status and location.

### FR10 — Event Logging
Relevant sensor data surrounding the event should be stored for later analysis.

## Non-Functional Requirements

- Low power consumption
- Compact electronics
- Reliable sensor sampling
- Fast accident detection
- Low false-positive rate
- Safe operation
- Modular hardware during prototyping
- Custom PCB in final implementation