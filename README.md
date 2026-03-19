# Battery Thermal Management System — LPC1768

![LPC1768](https://img.shields.io/badge/MCU-LPC1768-blue?style=for-the-badge)
![Keil](https://img.shields.io/badge/Compiler-Keil%20v4-orange?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-C-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

---

## Aim

To monitor battery temperature continuously and automatically control a cooling fan using a DC motor when temperature exceeds **25°C** and display the temperature and fan status on a **16x2 LCD display**.

---

## Abstract

Batteries generate heat during usage. If temperature is not controlled it damages the battery and causes safety issues. This project automatically monitors battery temperature using **LM35 sensor** and controls a cooling fan. When temperature reaches **25°C** the fan turns **ON**. When it drops below 25°C the fan turns **OFF**. Everything is displayed live on a **16x2 LCD**.

---

## Components Used

| Component | Quantity |
|---|---|
| LPC1768 Microcontroller | 1 |
| LM35 Temperature Sensor | 1 |
| LCD 16x2 | 1 |
| L293D Motor Driver IC | 1 |
| DC Motor | 1 |
| Potentiometer 10K | 1 |
| Power Supply 5V / 9V | 1 |

---

## Pin Connections

### LM35
| LM35 Pin | Connect To |
|---|---|
| Pin 1 VS+ | 3.3V |
| Pin 2 Vout | LPC1768 P0.23 |
| Pin 3 GND | GND |

### LCD 16x2
| LCD Pin | Connect To |
|---|---|
| Pin 1 VSS | GND |
| Pin 2 VDD | 5V |
| Pin 3 V0 | POT middle pin |
| Pin 4 RS | P2.0 |
| Pin 5 RW | GND |
| Pin 6 EN | P2.1 |
| Pin 11 D4 | P2.4 |
| Pin 12 D5 | P2.5 |
| Pin 13 D6 | P2.6 |
| Pin 14 D7 | P2.7 |
| Pin 15 BL+ | 5V |
| Pin 16 BL- | GND |

### L293D Motor Driver
| L293D Pin | Connect To |
|---|---|
| Pin 1 EN1 | P1.21 |
| Pin 2 IN1 | P1.20 |
| Pin 3 IN2 | GND |
| Pin 6 OUT2 | Motor − |
| Pin 7 OUT1 | Motor + |
| Pin 8 Vcc2 | 9V |
| Pin 16 Vcc1 | 5V |
| Pin 4,5,12,13 | GND |

---

## How It Works

1. LM35 reads battery temperature and gives analog voltage
2. LPC1768 reads voltage through ADC on pin P0.23
3. ADC value is converted to Celsius
4. Temperature is shown on LCD Line 1
5. If temperature >= 25°C → Fan ON → LCD shows Fan Status: ON
6. If temperature < 25°C → Fan OFF → LCD shows Fan Status: OFF
7. Repeats every 500ms

---

## LCD Output

```
+------------------+
| Temp: 28 C       |
| Fan Status: ON   |
+------------------+
```

---

## Result

- Temperature displayed on LCD every 500ms
- Fan turns ON automatically when temp >= 25°C
- Fan turns OFF automatically when temp < 25°C
- Fan status shown on LCD as ON or OFF

---

## Conclusion

This project successfully demonstrates automatic battery thermal management using LPC1768. The system protects the battery by cooling it when temperature is high. Useful in electric vehicles, laptops, solar systems and UPS batteries.

