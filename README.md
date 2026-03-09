**AI Vision Robot**

**About the Project**

This project is a small vision robot built with Arduino and C++.
The robot can move in many directions, avoid obstacles, and stream a live camera feed.

It uses an **Arduino Uno** for motor and sensor control.
An **ESP32-CAM** module sends the live camera video.

The robot uses **mecanum wheels**, so it can move sideways, diagonally, and rotate in place. Not just forward and backward.

I built this project with my robotics team. I am the **president of the robotics club**, and this project started from my curiosity about robots and AI systems.

**My Role**

I worked on most of the technical parts of the robot.

Things I did in this project:

- wrote the Arduino control code
- built the circuit and wired the components
- connected sensors and motors
- designed the robot body and layout
- debugged the system during testing

This project helped me learn how hardware and software work together in robotics.

**Hardware Used**

- Arduino Uno
- ESP32-CAM camera module
- Ultrasonic sensor (HC-SR04)
- IR sensors
- Bluetooth module HC-06
- Servo motor
- L293D motor driver
- DC gear motors
- Mecanum wheels
- Chassis
- Jumper wires
- Two 3.7V batteries

**Software**

Programming language:
Arduino C++

Development tool:
Arduino IDE

Libraries used in the code:
- FastLED
- Servo
- Ultrasound

**What the Robot Can Do**

Some features of the robot:
- streams live camera feed using ESP32-CAM
- controlled with a mobile app through Bluetooth
- can avoid obstacles automatically
- shows status using an RGB LED
- battery voltage warning with buzzer
- moves in all directions using mecanum wheels

**How It Works**

The robot has two main ways to operate.

**Mobile Control**

A mobile app sends commands through the Bluetooth module.
The Arduino reads the commands and moves the motors.

Because of the mecanum wheels, the robot can move sideways, diagonally, or rotate without turning first.

**Obstacle Avoiding**

The ultrasonic sensor checks the distance in front of the robot.If something gets too close, the robot stops moving forward and turns.
When the path is clear again, it moves forward.
This runs continuously when obstacle avoiding mode is active.

**Camera Feed**

The ESP32-CAM streams live video.
This lets the user see what the robot sees.

**Challenges I Faced**

One of the biggest problems was unstable sensor readings.

Sometimes the ultrasonic sensor gave wrong distance values.
This caused the robot to react too early or too late.

I fixed this by:

- adjusting the physical position of the sensor
- tuning the distance values in the code
- testing the robot many times until it behaved correctly

**What I Want to Improve**

If I continue this project, I want to add:
- full autonomous navigation
- better vision features like object recognition
- smarter decision making for the robot

**Code**

The full Arduino code for the robot is included in this repository.
