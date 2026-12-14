## **2 Ratings**

The module operates from a nominal 3.3 V or 5 V supply. The bus and analog input must be compatible with the selected supply.

### **2.1 Recommended Operating Conditions** {.section-page}

| Symbol | Description | Min. | Typ. | Max. | Unit |
|---|---|---:|---:|---:|---|
| `VCC` | Module supply voltage | — | 3.3 or 5 | — | V |
| `VI2C` | I2C logic-high and pull-up voltage | — | `VCC` | — | V |
| `fSCL` | I2C standard/fast clock | 100 | — | 400 | kHz |

The pull-up voltage follows VCC. A 3.3 V host connected to a 5 V module may require bidirectional level translation. The supply current includes the controller, indicators, pull-ups and sensor load.

R2 and R3 each provide a 10 kΩ pull-up. R9 connects VCC to SIG through 10 kΩ. The GT36537 connects SIG to ground. Closing JP5 adds C4 (1 µF) across the sensor.

### **2.2 Digital Interface and Firmware Characteristics**

| Parameter | Value | Description |
|---|---:|---|
| I2C addressing | 7-bit slave | Valid configurable addresses are `0x08..0x77` |
| Factory I2C address | `0x26` (7-bit) | Pass `0x26` directly to the host I2C library; `0x4C` is the 8-bit write address, not the device address |
| Device protocol | DDP v1.0 | Command transaction followed by an exact-length read transaction |
| Logical Device ID | `0x0106` | GT36537 identity; independent of the I2C address |
| Firmware / hardware | 1.0 / 1.0 | Current observable controller profile |
| Capability bitmap | `0x00000199` | I2C configuration, analog input, sensor data, watchdog, and persistent configuration |
| Raw digital sample | `0` to `4095` | 12-bit ADC code returned as an unsigned 16-bit little-endian value |
| ADC update interval | Approximately 20 ms | Background acquisition; an I2C read returns the latest published sample |
| Command processing delay | 2 to 5 ms | Use 5 ms conservatively before reading |
| Parameter write timeout | 250 ms | Parameter must arrive before expiry |

These values describe the currently documented digital behavior. Detailed DDP
commands and transaction sequences are provided in Chapter 3.

### **2.3 Onboard Interface Controller**

| Parameter | PY32F003L24D6TR |
|---|---|
| Core and memory | Arm Cortex-M0+, 16 KB Flash and 2 KB SRAM |
| Controller operating supply | 1.7 to 5.5 V for the x6 device |
| Controller ambient operating temperature | −40 to +85 °C for the x6 device |
| I2C peripheral | Standard-mode 100 kHz and Fast-mode 400 kHz, 7-bit addressing |
| Application path | PA2/ADC_IN2 acquires the GT36537 divider and publishes 12-bit codes over I2C. |

The supply and temperature limits above apply to the controller. The schematic, sensor or load limits, and board qualification determine the conditions for the assembled module.

The reviewed firmware profile configures 400 kHz and refreshes the 12-bit ADC sample approximately every 20 ms.

The host identifies the module through its DDP Device ID. An address acknowledgment confirms that a device responded on the bus.

### **2.4 Module-Level Characteristics**

The following characteristics are established for the current module
implementation and are described in the preceding sections.

| Characteristic | Current module specification |
|---|---|
| Nominal supply voltage | 3.3 V or 5 V |
| Digital interface | I2C, 7-bit slave |
| Factory I2C address | `0x26` |
| Configurable I2C address range | `0x08` to `0x77` |
| I2C clock modes | 100 kHz standard mode and 400 kHz fast mode |
| Sensor acquisition | 12-bit ADC |
| Raw digital output | 0 to 4095 |
| ADC update interval | Approximately 20 ms |
| Command processing delay | 2 to 5 ms |
| Direct analog access | `SIG` pad on the RAW Signal Header |

Component ratings apply to individual devices. The nominal operating points above apply to the assembled board.

### **2.5 Electrical Precautions**

A current-limited supply and a common ground protect the module during initial operation. The controller supply must remain at or below 5.5 V. Host inputs must tolerate the actual voltage on SDA, SCL and SIG.

The I2C lines also carry factory programming signals. Programming and reset functions are reserved for manufacturing and service. Connector installation and solder-link changes require the power supply to be disconnected.
