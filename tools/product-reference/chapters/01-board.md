## **1 The Board**

The DevLab I2C LDR Photoresistor Light Sensor (MPN **UE0164**) uses a GT36537 photoresistor and an onboard interface controller. The board exposes the analog sensor signal directly at the `SIG` pad and provides digital readings over I2C.

### **1.1 Bus Connections** {.section-page}

The populated 4-pin JST connector has a 1 mm pitch. The two optional positions carry the same power, data and clock lines.

### **1.2 Recommended Test Equipment**

| Equipment | Purpose |
|---|---|
| I2C-capable host | Discover the 7-bit address and read the module through DDP |
| High-impedance ADC or voltmeter | Observe the analog sensor signal at the `SIG` pad after confirming its voltage range |
| Reference lux meter | Calibrate relative light readings when absolute illuminance is needed |

### **1.3 Board Identification**

| Item | Value |
|---|---|
| Product | DevLab I2C LDR Photoresistor Light Sensor |
| Manufacturer Part Number (MPN) | UE0164 |
| Sensor | GT36537 photoresistor (LDR) |
| Digital interface | I2C, DevLab Device Protocol (DDP) |
| User connections | `GND`, `VCC`, `SDA`, `SCL`, and the `SIG` pad |
| Controller | PY32F003L24D6TR |
| Product Reference | Version 1.1.0 |

### **1.4 Board Components and Features**

| Component / feature | Function |
|---|---|
| GT36537 LDR | Changes resistance with incident light |
| Onboard controller | Acquires the sensor signal and responds on I2C |
| Populated I2C connector | Power and bus connection |
| Optional I2C connector positions | Additional physical access to the same bus after assembly |
| `SIG` pad | Direct access to the analog sensor signal |
| Power and user LEDs | Indicators identified by the pinout |
| `TX`, `RX`, and `RST` pads | Service labels shown in the pinout; not general-purpose host connections |

### **1.5 Board Layout and Reference Designators** {.section-page}

The photoresistor and R9 form the divider at J2. JP5 selects the filter capacitor, and JP1 connects the divider to PA2.

![UE0164 board topology.](../../../hardware/resources/unit_topology_v_1_0_0_ue0164_i2c_ldr_photoresistor_light_sensor.png){width=6.2in}

### **1.6 Board Views** {.section-page}

![UE0164 top view with components.](../../../hardware/resources/unit_top_v_1_0_ue0164_i2c_ldr_light_sensor_3d.png){width=4.25in}

![UE0164 bottom view.](../../../hardware/resources/unit_btm_v_1_0_ue0164_i2c_ldr_light_sensor_3d.png){width=4.25in}

### **1.7 Handling** {.section-page}

Handling requires ESD protection and an unobstructed optical surface. Power remains disconnected during connector or solder-link changes.
