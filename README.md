# Real-Time Object Avoidance Drone

## Overview
This project implements a real-time obstacle avoidance mechanism for a drone using an Arduino microcontroller and ultrasonic sensors. The system continuously monitors the distance to nearby objects and dynamically alters the drone’s motion to prevent collisions.

## Problem Statement
Autonomous drones operating in unknown environments are prone to collisions due to sudden obstacles. This project addresses the challenge of enabling basic real-time obstacle detection and avoidance using low-cost sensors and embedded control logic.

## Components Used
- Arduino Uno/Nano
- Ultrasonic Sensor (HC-SR04)
- DC Motors with motor driver
- Power supply

## System Working
The ultrasonic sensor measures the distance to obstacles by transmitting and receiving ultrasonic pulses. The Arduino calculates the distance based on the echo time.  
If the measured distance falls below a predefined threshold, the control logic triggers corrective motor actions such as stopping or changing direction to avoid collision.

## Key Learnings
- Interfacing ultrasonic sensors with microcontrollers
- Real-time decision making using embedded C
- Threshold-based control logic
- Debugging sensor noise and timing issues

## Future Improvements
- Implementing PID-based motion control
- Using multiple sensors for better spatial awareness
- Integrating IMU or vision-based obstacle detection

This project was developed as part of a hands-on learning initiative to strengthen embedded systems and real-time control concepts.

