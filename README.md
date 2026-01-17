# Object Detection Sensor

An Arduino-based Object Detection Sensor developed as part of Project Based Learning (Basic Electronics).  
The project focuses on detecting nearby obstacles and alerting the user using an audible buzzer, addressing real-world accessibility and safety challenges.

---

## Project Overview

Visually impaired individuals often face difficulty detecting obstacles while moving independently. Traditional walking sticks are passive and do not provide active warnings.

This project implements a real-time object detection system using sensor technology and embedded programming. When an object is detected within a predefined range, the system alerts the user using a DC buzzer.

---

## Objectives

- Detect obstacles within approximately 30 cm  
- Provide an audible alert using a DC buzzer  
- Use Arduino UNO as the control unit  
- Ensure safe current handling using a transistor  
- Build a low-cost and portable embedded system  

---

## Components Used

- Arduino UNO  
- HC-SR04 Distance Sensor  
- DC Active Buzzer  
- NPN Transistor (2N2222A)  
- Resistor (1 kΩ)  
- Diode (1N4007)  
- 9V Battery  
- Breadboard and Jumper Wires  

---

## Circuit Description

- The sensor’s Trigger and Echo pins are connected to Arduino digital pins.  
- Arduino processes the sensor data and calculates the distance.  
- When the object is within the threshold distance:
  - Arduino sends a HIGH signal to the transistor base through a 1 kΩ resistor  
  - The transistor switches ON the buzzer  
- A flyback diode is connected across the buzzer to protect the circuit from voltage spikes.

---

## Working Principle

1. The sensor emits a signal and receives the reflected response.  
2. Arduino measures the response time.  
3. Distance is calculated in centimeters.  
4. If the distance is less than or equal to 30 cm, the buzzer is activated.  
5. Otherwise, the buzzer remains off.  

Debugging data is displayed using the Serial Monitor.

---

## Software Implementation

The software is written in Arduino C++ and performs the following tasks:
- Sensor triggering  
- Echo time measurement  
- Distance calculation  
- Decision-based buzzer control  

---

## Results

- Accurate obstacle detection within the defined range  
- Stable buzzer operation using transistor switching  
- Reliable performance during testing and demonstration  

---

## Challenges Faced

- Initial buzzing issues were resolved by correcting diode orientation  
- Grounding issues were solved using a common ground  
- Power polarity was verified to prevent component damage  

---

## Conclusion

This project demonstrates a practical embedded systems application that integrates electronics, microcontroller programming, and real-world problem solving. It highlights how simple components can be combined to develop effective and affordable assistive solutions.

---

## Authors

- Mohammad Saim  
- Surya Pratap Singh  

Jaypee Institute of Information Technology, Noida  
Basic Electronics – Project Based Learning
