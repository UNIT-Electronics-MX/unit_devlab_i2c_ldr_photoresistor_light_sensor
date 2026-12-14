## **5 Board Operation**

### **5.1 Light Measurement**

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x26` and Device ID `0x0106`. The host requests a sample with selector `0x60` or `0x80`. After a 5 ms processing interval, a separate read returns two bytes, least significant byte first. Valid readings span 0 to 4095. The controller refreshes the measurement approximately every 20 ms.

| Condition or data | Interpretation |
| --- | --- |
| Steady light | The moving average settles near the corresponding divider voltage expressed in ADC counts. |
| Light level rises | SIG falls first. The digital value follows over the averaging window. |
| Sensor shaded | The LDR resistance increases and SIG rises toward VCC. |

### **5.2 Application Behavior**

The unloaded divider follows `VSIG = VCC × RLDR / (10 kΩ + RLDR)`. At 10 kΩ the output equals half the supply. A threshold for switching a lamp on at dusk therefore lies above the threshold for switching it off at dawn. Absolute illuminance requires calibration with the final optical assembly.
