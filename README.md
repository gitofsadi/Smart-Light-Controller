# Smart Light Controller using Arduino

A simple Arduino-based Smart Light Controller that automatically turns ON an LED when the surrounding environment becomes dark and turns it OFF when sufficient light is available.

---

## Project Overview

This project uses an LDR (Light Dependent Resistor) to detect ambient light intensity. Based on the sensor reading, the Arduino controls an LED automatically.

### Features

* Automatic light detection
* Automatic LED control
* Low-cost implementation
* Beginner-friendly Arduino project
* Suitable for Smart Home applications

---

## Components Required

| Component     | Quantity  |
| ------------- | --------- |
| Arduino UNO   | 1         |
| LDR Sensor    | 1         |
| LED           | 1         |
| 220Ω Resistor | 1         |
| 10kΩ Resistor | 1         |
| Breadboard    | 1         |
| Jumper Wires  | As Needed |

---

## Circuit Connections

### LDR Connection

LDR Pin 1 → 5V

LDR Pin 2 → A0

10kΩ Resistor → Between A0 and GND

### LED Connection

LED Positive (+) → Pin 13

LED Negative (-) → 220Ω Resistor → GND

---

## Working Principle

1. The LDR senses the surrounding light intensity.
2. Arduino continuously reads the LDR value through Analog Pin A0.
3. When the environment becomes dark, the LDR value decreases.
4. Arduino turns ON the LED.
5. When sufficient light is available, Arduino turns OFF the LED.

---

## Arduino Code

```cpp
int ldrPin = A0;
int ledPin = 13;

void setup()
{
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
}

void loop()
{
  int lightValue = analogRead(ldrPin);

  Serial.print("LDR Value: ");
  Serial.println(lightValue);

  if(lightValue < 400)
  {
    digitalWrite(ledPin, HIGH);
  }
  else
  {
    digitalWrite(ledPin, LOW);
  }

  delay(100);
}
```

---

## Expected Output

| Light Condition | LED Status |
| --------------- | ---------- |
| Bright Room     | OFF        |
| Dark Room       | ON         |

---

## Applications

* Smart Home Automation
* Street Lighting Systems
* Energy Saving Systems
* Automatic Room Lighting
* Industrial Automation

---

## Future Improvements

* Relay-based AC bulb control
* IoT monitoring using ESP32
* Mobile app control
* Solar-powered smart lighting
* Motion sensor integration

---

## Folder Structure

```text
Smart-Light-Controller/
│
├── Arduino_Code/
│   └── smart_light.ino
│
├── Circuit_Diagram/
│   └── circuit_diagram.png
│
├── Images/
│   ├── setup.jpg
│   └── output.jpg
│
├── LICENSE
├── README.md
└── .gitignore
```

---

## How to Run

1. Install Arduino IDE.
2. Connect Arduino UNO to your computer.
3. Upload the code.
4. Build the circuit according to the diagram.
5. Open Serial Monitor.
6. Test by covering the LDR sensor.

---

## Author

Sadiii

Department of Electrical and Electronic Engineering (EEE)

Metropolitan University

Bangladesh

---

## License

This project is licensed under the MIT License.
