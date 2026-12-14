ESP32 Automatic Car Parking Sensor

Summary:

This project is an ultrasonic car parking assistance system built using an ESP32 and an HC-SR04 ultrasonic sensor.

What it does:

It detects nearby obstacles behind a vehicle by measuring the distance between the sensor and surrounding objects. Based on the measured distance, the system provides feedback to indicate how close the vehicle is to an obstacle, helping the driver park more safely and accurately.

Components used:

ESP32, HC-SR04 Ultrasonic Sensor, LEDs.

How It Works:

The HC-SR04 ultrasonic sensor sends out an ultrasonic pulse and measures how long it takes for the reflected sound wave to return.

The ESP32 uses this time to calculate the distance to the nearest obstacle using the formula: (wave_speed * total_time)/2.

Based on the calculated distance, the system determines how close the vehicle is to the obstacle and activates the appropriate warning signal. The closer the obstacle gets, the more urgent the warning becomes.

Languages and extra stuff I used:

C++ (Arduino), ESP32, Ultrasonic Distance Measurement, Wokwi Simulator.

Test it yourself:

https://wokwi.com/projects/483379952174454785
