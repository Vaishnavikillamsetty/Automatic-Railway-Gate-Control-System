# Automatic Railway Gate Control System

An Arduino model of a railway gate that moves by itself when something comes close to the sensor.

![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)

This is a hardware project, so there is no website to open. You can build it with real parts or try it in [Tinkercad Circuits](https://www.tinkercad.com/circuits).

## How it works

```mermaid
flowchart LR
    S["Ultrasonic sensor<br/>measures distance"] --> A{"Closer than<br/>20 cm?"}
    A -- "yes" --> C["Servo to 90°<br/>gate closes"]
    A -- "no" --> O["Servo to 0°<br/>gate opens"]
    C --> S
    O --> S
```

The Arduino repeats this several times a second and prints each distance to the Serial Monitor.

## Parts

- Arduino Uno or Nano
- HC-SR04 ultrasonic sensor
- Servo motor
- Breadboard and jumper wires

## Wiring

These are the pins used in `railway.ino`:

| Part | Pin | Arduino |
| --- | --- | --- |
| HC-SR04 | TRIG | 2 |
| HC-SR04 | ECHO | 3 |
| HC-SR04 | VCC, GND | 5V, GND |
| Servo | Signal | 9 |
| Servo | Power, ground | 5V, GND |

![Circuit made in Tinkercad, with an Arduino Uno, an ultrasonic sensor and two servo motors](circuit.jpeg)

**The picture shows a different version,** with two servos and the sensor on other pins. Follow the table for the code in this repository, or change the pin numbers at the top of `railway.ino`.

## Run it

1. Open `railway.ino` in the [Arduino IDE](https://www.arduino.cc/en/software).
2. Wire the parts as shown in the table and connect the board by USB.
3. Choose your board and port under **Tools**, then click **Upload**.
4. Open the Serial Monitor at 9600 baud.
5. Move a toy train or your hand to within 20 cm of the sensor. The servo should turn.

To change the distance, edit `if (distance < 20)`.

## Current limits

It is a tabletop model with one sensor. It cannot tell a train from any other object, and it has no backup power or warning signal, so it is not suitable for a real crossing.

## Ideas for later

A second sensor to confirm the train has passed, warning lights and a buzzer, and alerts through an ESP32.

## Author

Built by [Vaishnavi Killamsetty](https://github.com/Vaishnavikillamsetty). Free for educational use.
