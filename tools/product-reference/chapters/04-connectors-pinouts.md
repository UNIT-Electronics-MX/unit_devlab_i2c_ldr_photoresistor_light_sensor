## **4 Connectors and Pinouts**

The connector and pad labels below correspond to the top and bottom views of the UE0164.

### **4.1 Board Pinout** {.section-page}

![UE0164 LDR Photoresistor Light Sensor pinout, top and bottom views.](../../../hardware/resources/unit_pinout_v_1_0_ue0164_i2c_ldr_photoresistor_light_sensor_en.png){width=5.4in}

**Figure 4.1 — UE0164 pinout, English version.** The Spanish version is linked
in Section 8.

### **4.2 Connection Groups** {.page-break}

| Group | Signals | Purpose |
|---|---|---|
| Qwiic I2C connector | `GND`, `VCC`, `SDA`, `SCL` | Power and I2C bus connections |
| Direct contacts | `VCC`, `GND`, `SIG` | Power and direct access to the analog sensor signal |
| Service pads | `TX`, `RX`, `RST` | Factory diagnostics |

### **4.3 Solder Links**

| Link | Closed | Open |
|---|---|---|
| JP1 (I2C) | PA2 samples the divider | J2 remains active while PA2 is isolated |
| JP5 (SNS) | C4 filters the output | The divider operates without C4 |

Solder changes require the module to be disconnected from power.
