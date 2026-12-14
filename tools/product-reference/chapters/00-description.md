## **Description**

The DevLab I2C LDR Photoresistor Light Sensor (MPN **UE0164**) measures relative light levels with a GT36537 photoresistor and a 10 kΩ resistor. As illumination increases, the resistance of the photoresistor falls. The voltage at SIG and the corresponding ADC reading both decrease.

### **Applications**

- Automatic display brightness control
- Daylight detection with separate on and off thresholds
- Relative light monitoring in enclosed equipment
- Comparison of optical filters and enclosure windows

### **DevLab Format Compatibility**

One populated four-pin, 1 mm connector and two optional positions share GND, VCC, SDA and SCL. The RAW Signal Header provides direct access to the divider voltage at SIG. An external ADC and the onboard controller can observe the same signal.

### **Hardware Features**

- PY32F003 controller with 12-bit analog-to-digital conversion
- Nominal 3.3 V or 5 V supply
- Selectable averaging over 1, 4, 8, 16 or 24 samples
- SNS link for the 1 µF filter and I2C link for the controller input
- Power and user indicators

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x26` and Device ID `0x0106`.
