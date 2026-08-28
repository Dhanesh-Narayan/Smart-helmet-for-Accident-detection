# Accident Detection Algorithm

## Objective

Determine whether the helmet has experienced a potentially serious accident by analyzing multiple sensor measurements rather than relying on a single threshold.

## Initial Detection Concept

The system will monitor:

- Linear acceleration
- Angular velocity
- Orientation change
- Post-impact movement

A potential accident may be indicated by a combination of:

1. Sudden acceleration spike
2. Significant rotational movement
3. Significant orientation change
4. Abnormal motion following the event

## Decision Process

Sensor data
→ Calculate relevant motion parameters
→ Detect abnormal event
→ Combine multiple indicators
→ Calculate accident confidence
→ If confidence is high, trigger rider warning
→ Start cancellation timer
→ If rider cancels, return to monitoring
→ If rider does not cancel, obtain location
→ Send emergency alert
→ Log event

## Important Note

Thresholds and decision logic will initially be treated as experimental parameters.

They will be determined and refined using real sensor data collected during controlled tests.