# Arduino Uno Traffic Light with LCD Countdown

[![Run on Wokwi](https://img.shields.io/badge/Run%20on-Wokwi-00b8d4?style=for-the-badge&logo=arduino&logoColor=white)](https://wokwi.com/projects/481507327664115713)

A simple traffic light simulation using an Arduino Uno, three LEDs, and a 16x2 I2C LCD that shows the active light and a live countdown.

## Demo

[▶ Open the live simulation on Wokwi](https://wokwi.com/projects/481507327664115713)

![Circuit diagram](docs/circuit.png)

## How It Works

The sketch cycles through Green → Yellow → Red. For each phase it turns on one LED, turns the other two off, and counts down on the LCD once per second.

| Light  | Duration |
| ------ | -------- |
| Green  | 30 sec   |
| Yellow | 5 sec    |
| Red    | 30 sec   |

## Components

| Part                | Qty | Notes                |
| ------------------- | --- | -------------------- |
| Arduino Uno         | 1   |                      |
| LED (green)         | 1   |                      |
| LED (yellow)        | 1   |                      |
| LED (red)           | 1   |                      |
| Resistor 220 Ω      | 3   | One per LED          |
| LCD 1602 (I2C)      | 1   | Address `0x27`       |

## Pin Connections

| Component    | Arduino Pin |
| ------------ | ----------- |
| Green LED    | D10         |
| Yellow LED   | D9          |
| Red LED      | D8          |
| LCD SDA      | A4          |
| LCD SCL      | A5          |
| LCD VCC      | 5V          |
| LCD GND      | GND         |

## Libraries

- [LiquidCrystal I2C](https://github.com/johnrickman/LiquidCrystal_I2C)

## Run It

**Online (easiest):** click the **Run on Wokwi** button above.

**Locally:** copy `diagram.json`, `sketch.ino`, and `libraries.txt` into a new Wokwi project, or use the Wokwi extension for VS Code.

## Project Structure

```
.
├── sketch.ino        # Arduino code
├── diagram.json      # Wokwi circuit
├── libraries.txt     # Wokwi library list
├── docs/
│   └── circuit.png   # Screenshot of the circuit
└── README.md
```

## Author

Renz C. Vinuya
