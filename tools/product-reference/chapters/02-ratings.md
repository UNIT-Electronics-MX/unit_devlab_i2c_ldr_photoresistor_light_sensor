## **2 Ratings**

This chapter summarizes the electrical operating conditions and interface
characteristics relevant to integrating the DevLab I2C GT36537 LDR Ambient Light Sensor. It covers the
module supply, I2C operation, analog sensor path, and controller capabilities. Use these ratings to select a compatible
power source and host interface and to identify the electrical characteristics
that require application-specific verification.

### **2.1 Recommended Operating Conditions** {.section-page}

| Symbol | Description | Min. | Typ. | Max. | Unit |
|---|---|---:|---:|---:|---|
| `VCC` | Module supply voltage | — | 3.3 or 5 | — | V |
| `VI2C` | I2C logic-high and pull-up voltage | — | `VCC` | — | V |
| `fSCL` | I2C standard/fast clock | 100 | — | 400 | kHz |
| `VSIG` | Analog sensor signal voltage range at the `SIG` pad | — | Not specified | — | V |
| `ICC` | Module supply current | — | Not specified | — | mA |
| `TA` | Module ambient operating temperature | Not specified | — | Not specified | °C |

The `VCC` values are the supported nominal operating points; they are not
complete-module absolute maximum ratings. The validated continuous supply
range around each nominal point is not specified.

Use a current-limited source during initial bring-up. The I2C pull-ups follow
the module supply, so the host must tolerate the actual bus voltage. When the
module operates at 5 V with a 3.3 V host, bidirectional level translation may
be required.

The Rev 1.0 divider uses R9 (10 kΩ) from VCC to `SIG` and the GT36537 from `SIG` to ground. Closing `SNS` connects C4 (1 µF) from the signal to ground. The expected divider voltage falls as illumination lowers the LDR resistance. Verify the actual signal range in the final setup.
Module current consumption must include the controller, indicators, pull-ups,
and sensor load. The complete-module ambient-temperature range has not been
qualified. The schematic shows 10 kΩ pull-ups to `VCC` on SDA and SCL (R2 and R3). Bus capacitance and complete-module absolute maximum ratings still require verification.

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
| Pending setter timeout | 250 ms | Parameter must arrive before expiry |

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

The common DevLab Arduino stack uses `DevLabDDP` for device identity, capabilities, and command encoding, and `DevLab_Interface` for the host transport over Arduino `Wire`. Use the module library when one is provided. Standalone sketches can also issue the same DDP commands through `Wire`. A host clock setting or an address acknowledgment does not qualify the board or identify the firmware. See Chapter 8 for the host libraries and the firmware revision used for the profile.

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

Additional characteristics such as complete-module absolute maximum ratings,
supply-current limits, guaranteed analog-output accuracy, calibrated lux
accuracy, board-level operating-temperature range, and environmental
qualification are not specified unless explicitly stated elsewhere in this
Product Reference.

Component-level ratings shall not be interpreted as guaranteed ratings of the
complete module.

### **2.5 Electrical Precautions**

1. Use a current-limited 3.3 V or 5 V supply during engineering bring-up.
2. Verify connector orientation and establish a common ground before applying power.
3. Do not exceed the controller upper operating-voltage limit of 5.5 V.
4. When operating the module at 5 V, verify host compatibility with the actual voltage present on the `SDA`, `SCL`, and `SIG` pads. Use appropriate level translation when required.
5. During normal operation, use the I2C connection points only for I2C communication. The same physical signals are shared with the controller's factory programming and debugging functions; SWD is not provided as a separate user interface.
6. Do not attempt firmware replacement or external debugging through the I2C connection points. Programming, debugging, and reset functions are reserved for manufacturer use and factory diagnostics.
7. Remove power before cutting, soldering, or reworking the I2C disable bridge or optional connector positions.
8. Verify the released module schematic, component specifications, and interface documentation before production integration.
