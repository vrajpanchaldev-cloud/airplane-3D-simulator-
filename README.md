# airplane-3D-simulator-
it is my new project which is airplane 3d simulator in which 3D plane that pins, nose, and rolls as I tilt the sensor, with an artificial horizon and PULL UP, STALL, and BANK ANGLE alarms. All with Arduino UNO/Nano, MPU6050 (from a drone board), and a 0.96" OLED. In this i have use Arduino UNO but you can also use Arduino NANO

# Diagram
![Diagram](https://github.com/vrajpanchaldev-cloud/airplane-3D-simulator-/blob/main/Arduino%20Airplane%20Simulator%20Wiring%20Diagram.png?raw=true)

# 3D airplane simulator
code for arduino/microcontroller with 0.96" (128x64) OLED display, MPU6050 sensor, buzzer, and button

# Required libraries 

- `Wire.h`
- `Adafruit_GFX.h`
- `Adafruit_SSD1306.h`

# Connection output 

| component | pin/connection | note |
| --------- | -------------- | ---- |
| **0.96" (128x64) OLED Display** | **SDA** → A5<br>**SCL** → A4<br>**VCC** → 3.3V<br>**GND** → GND | I2C Address: - `0x3C` |
| **MPU6050** | **SDA** → A5<br>**SCL** → A4<br>**VDC** → 3.3V<br>**GND** → GND | shares the I2C bus |
| **Buzzer** | **Signal (+)** → D8<br>**GND (-)** → GND | pin set to `BUZZER 8` |
| **Button** | **Pin** → D2<br>**Outro side** → GND | pin set to `BOTAO 2` |
