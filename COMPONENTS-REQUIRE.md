`# Team Number-06: Hardware Components & Circuit Architecture

> **Project Overview:** Breakdown of the microcontroller, display, actuator, and driver components used in the ESP32-based circuit diagram.

---

## Technical Specifications

| Feature | Details |
| :--- | :--- |
| **Microcontroller** | ESP32 DevKit V1 (3.3V Logic, Wi-Fi/BLE Capable) |
| **Display Interface** | 16×2 Character LCD with I2C Backpack (`SDA` / `SCL`) |
| **Actuator & Driver** | 28BYJ-48 5V Unipolar Stepper Motor + ULN2003 Driver Board |
| **User Inputs** | 3 × Momentary Tactile Push Buttons |
| **Audio Output** | 5V Piezo Buzzer driven via NPN Transistor & 4.7 kΩ Base Resistor |
| **Power Supply** | External 5V DC Source (Motor & Buzzer) + 3.3V/5V Logic Rail |

---

## Circuit Components Matrix

| Sl. | Component Name | Qty | Type / Specification | Role in Circuit |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **ESP32 Development Board** | 1 | 30-Pin ESP32 DevKit V1 | Central controller managing logic, UI, motor steps, and alerts |
| **2** | **ULN2003 Stepper Driver** | 1 | 4-Phase Darlington Array Module | Amplifies 3.3V ESP32 control signals (`IN1`–`IN4`) to drive motor coils |
| **3** | **28BYJ-48 Stepper Motor** | 1 | 5V 4-Phase Unipolar Geared Stepper | Provides precise rotational positioning/mechanical movement |
| **4** | **16×2 I2C LCD Display** | 1 | Alphanumeric LCD with PCF8574 I2C Adapter | Displays date, time, menu status, and system feedback |
| **5** | **Tactile Push Buttons** | 3 | 4-Pin Momentary Switches | User interface controls (e.g., Mode/Set, Up/Next, Select/Confirm) |
| **6** | **Piezo Buzzer** | 1 | 5V Electromagnetic/Piezo Sounder | Generates audible alarms and button feedback tones |
| **7** | **NPN Transistor** | 1 | TO-92 General Purpose NPN (e.g., 2N2222 / BC547) | Switches the 5V buzzer load safely from a 3.3V ESP32 GPIO pin |
| **8** | **Resistor** | 1 | 4.7 kΩ, 1/4W Through-Hole | Limits base current from the ESP32 GPIO to the NPN transistor |
| **9** | **DC Power Source** | 1 | 5V Regulated Supply | Supplies dedicated 5V power and common ground to peripherals |`