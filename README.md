# MULTIFUNCTIONAL-VEHICLE-SECURITY-DRIVER-SAFETY-SYSTEM-
Smart vehicle security system using Raspberry Pi with fingerprint authentication, GSM theft alerts, GPS tracking, and ADXL-based accident detection with automatic motor cutoff for rider safety

Objectives

•	To design a fingerprint-based biometric authentication mechanism that permits ignition only for authorized users.

•	To implement an IR-sensor-based handlebar/safety monitoring mechanism that triggers PWM-based speed reduction when the rider's grip is released.

•	To interface a GPS module for continuous, real-time location tracking of the vehicle.

•	To use a GSM module for sending theft alerts and accident notifications via SMS to the owner or emergency contacts.

•	To use an ADXL accelerometer to detect abnormal tilt or impact indicating a possible accident.

•	To integrate all subsystems under a Raspberry Pi controller with a robust and low-latency control algorithm.


Working Principle

•	Step 1 – Authentication: On power-on, the system prompts for a fingerprint scan. The scanned template is matched against enrolled templates stored in the fingerprint module's memory.

•	Step 2 – Ignition Control: If the fingerprint matches, the Raspberry Pi enables the ignition relay/motor circuit through the L298N driver. If it does not match after a defined number of attempts, the system locks ignition and sends a theft-alert SMS with the last known GPS location via the GSM module.

•	Step 3 – Handlebar Safety Monitoring: While the vehicle is running, the IR sensor continuously checks for handlebar grip/presence. If the grip is released during motion, the Raspberry Pi reduces the PWM duty cycle supplied to the motor driver, gradually cutting motor speed to prevent an uncontrolled vehicle.

•	Step 4 – Accident Detection: The ADXL accelerometer continuously streams acceleration data. A sudden change beyond a calibrated threshold (indicating a fall or collision) is flagged as a probable accident.

•	Step 5 – Emergency Alert: On accident detection, the system fetches the current coordinates from the GPS module and sends an SMS containing a Google Maps location link to the emergency contact(s) via the GSM module, and simultaneously activates a local buzzer alert.


Results

The results confirm that the integrated system reliably restricts ignition to authorized users, responds promptly to unsafe handlebar release, and detects and reports accident conditions with acceptable latency for a prototype system, validating the overall design approach.
