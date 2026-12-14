# arduino-ultrasonic-distance
Arduino project for measuring distance with an ultrasonic sensor.
# Arduino Ultrasonic Distance Sensor

Arduino project for measuring distance with an ultrasonic sensor (HC-SR04).

## Components

- Arduino Uno (or Nano / Mega)
- HC-SR04 ultrasonic distance sensor
- Breadboard
- Jumper wires

## Wiring

| HC-SR04 Pin | Arduino Pin |
| ----------- | ----------- |
| VCC         | 5V          |
| GND         | GND         |
| TRIG        | D9          |
| ECHO        | D10         |

## How It Works

The sensor sends an ultrasonic pulse from the `TRIG` pin and measures how long the echo takes to return on the `ECHO` pin. Distance in centimeters is calculated from the pulse duration:

```text
distance_cm = duration * 0.0343 / 2
```

## Getting Started

1. Connect the sensor to the Arduino using the wiring table above.
2. Open the `.ino` sketch in the Arduino IDE.
3. Select your board and port under **Tools**.
4. Click **Upload**.
5. Open **Serial Monitor** at `9600` baud to view distance readings.

## License

MIT
