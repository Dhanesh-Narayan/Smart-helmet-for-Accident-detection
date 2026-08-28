# System State Machine

The firmware will operate using different system states.

## States

### IDLE
Helmet is not detected as being worn.

### MONITORING
Helmet is worn and sensor data is continuously monitored.

### POSSIBLE_ACCIDENT
Sensor readings indicate an abnormal event.

### WARNING
The rider is warned and given a cancellation period.

### CANCELLED
The rider confirms that there is no emergency.

### ALERT
The cancellation period expires without rider response.

### LOCATION
The system obtains the current location.

### EMERGENCY_NOTIFICATION
The system sends the emergency alert.

### LOGGING
The event and relevant sensor data are stored for later analysis.

## Basic Transition

IDLE
→ MONITORING
→ POSSIBLE_ACCIDENT
→ WARNING
→ CANCELLED

or

IDLE
→ MONITORING
→ POSSIBLE_ACCIDENT
→ WARNING
→ ALERT
→ LOCATION
→ EMERGENCY_NOTIFICATION
→ LOGGING
→ MONITORING