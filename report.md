# Task 9: Tinkercad – Ultrasonic Sensor & Radar System

## Introduction

For this task, I explored **Tinkercad**, an online platform that allows simulation of electronic circuits without needing physical components. This was my first time working with Tinkercad, and it helped me understand how circuits behave in a practical way.

The main goal of this task was to:
- Simulate a distance measurement system using an ultrasonic sensor.
- Build a simple radar system using an ultrasonic sensor and a servo motor.

---

## Getting Started with Tinkercad

I started by creating an account on Tinkercad and exploring the interface. The platform provides a "Circuits" section where we can add components like Arduino boards, sensors, motors, wires,etc.

Initially, I spent some time understanding:
- How to place components
- How to connect wires properly
- How to use the code editor (but my friend's helped me to learn this things)

---

## Part 1: Ultrasonic Sensor Distance Measurement

### Objective

To measure the distance between an object and the ultrasonic sensor and display the result on the serial monitor.

### Components Used

- Arduino Uno
- Ultrasonic Sensor (HC-SR04)
- Breadboard
- Jumper wires

### Working Principle

The ultrasonic sensor works by:
1. Sending an ultrasonic wave.
2. Receiving the reflected wave from an object.
3. Calculating the time taken for the wave to return.

Using this time, the distance is calculated.

### My Implementation

I connected the sensor to the Arduino:
- VCC → 5V
- GND → GND
- TRIG → Digital Pin
- ECHO → Digital Pin

Then i used the simple Aurdino program to:
- Trigger the sensor
- Measure the time of the echo
- Convert it into distance (in cm)
- Display the result in the Serial Monitor

### Output

When I ran the simulation, I could see the distance changing based on the position of the object in front of the sensor. This helped me clearly understand how real-world sensors work.

---

## Part 2: Radar System Using Ultrasonic Sensor and Servo Motor

### Objective

To create a basic radar system that scans an area and detects objects.

### Components Used

- Arduino Uno
- Ultrasonic Sensor
- Servo Motor
- Breadboard
- Jumper wires

### Working Concept

In this setup:
- The servo motor rotates from 0° to 180°.
- The ultrasonic sensor scans for objects at different angles.
- Distance data is collected at each angle.

This mimics how a basic radar system works.

### My Implementation

I mounted the ultrasonic sensor on the servo motor in the simulation.

Then I:
- Programmed the servo to rotate step by step.
- Measured distance at each angle.
- Printed angle and distance values in the Serial Monitor.

### Output

The serial monitor displayed values like:
Angle: 30° | Distance: 20 cm  
Angle: 60° | Distance: 15 cm  

This gave a clear idea of how objects are detected in different directions.

---

## What I Learned

Through this task, I understood:

- How to use Tinkercad for circuit simulation
- Basics of ultrasonic sensors and how they measure distance
- How servo motors work and how to control them
- The basic idea behind radar systems

This task made it easier to visualize how hardware and code work together.


---

## Conclusion

This task was very useful in building my understanding of sensors and basic embedded systems. Tinkercad made it easy to experiment without worrying about hardware damage. Overall, it was a great hands-on learning experience.

---

## Screenshot & Recording's





