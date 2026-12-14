## **3 Functional Overview**

The DevLab I2C GT36537 LDR Ambient Light Sensor combines a GT36537
photoresistor (LDR), wired as a voltage divider, with an onboard controller.
The module provides two ways to observe light level: digital readings over
I2C and direct access to the analog sensor signal at the `SIG` pad.

The GT36537 LDR itself is an analog device. The onboard controller samples its
output, applies the selected averaging, and provides the latest raw reading
through DevLab Device Protocol (DDP) v1.0.

### **3.1 Functional Block Diagram** {.section-page}

Ambient light changes the GT36537 LDR resistance, and the voltage divider turns that change into the analog sensor signal. This signal follows two paths: direct analog access at the `SIG` pad (Path 1), and acquisition by the controller ADC for digital access over I2C (Path 2).

![](../assets/functional_block_diagram.png){width=6in}

**Figure 3.1 — Functional block diagram.** `SIG` names the physical pad; the
analog sensor signal is the voltage it carries. The `SNS` (JP5) and `I2C` (JP1)
solder links add C4 to the divider output and connect the signal to PA2,
respectively, in the Rev 1.0 schematic. The
factory programming interface is reserved for service (Section 3.8).

### **3.2 Operating Modes**

| Mode | Connection | User-visible result |
|---|---|---|
| Digital I2C | `VCC`, `GND`, `SDA`, and `SCL` | Averaged 12-bit raw light reading through DDP |
| Direct analog | `VCC`, `GND`, and `SIG` | Analog sensor signal (light-dependent voltage) for a host ADC or measurement instrument |

Both modes observe the same sensor path. An I2C read returns the latest
available sample; it does not trigger a new light measurement. The direct
analog output may be used independently for development, comparison, or
application-specific calibration.

The module has no mode setting: the mode is determined only by which contacts
are connected. The following table is informational guidance.

| Situation | Suggested mode | Reason |
|---|---|---|
| The host has an I2C bus and a relative reading is sufficient | Digital I2C | The averaged 12-bit reading is provided through DDP; the host needs no ADC |
| Several I2C modules share one bus | Digital I2C | Each module has its own address, configurable within `0x08..0x77` |
| The host has a free ADC input but no free I2C bus | Direct analog | Needs only `VCC`, `GND`, and `SIG`; verify the signal range first (Chapter 2) |
| Characterizing or comparing the sensor with an instrument | Direct analog | The analog sensor signal is available independently of the I2C interface |
| Cross-checking the digital reading against an external measurement | Both | Both modes observe the same sensor path |

### **3.3 Digital Light Measurement**

The onboard ADC produces an unsigned 12-bit value. The Rev 1.0 schematic has
R9 from `VCC` to `SIG` and the LDR from `SIG` to ground. As light lowers
LDR resistance, `SIG` voltage and the raw count are expected to fall. The optical assembly determines the magnitude of the change.

| Measurement property | Value |
|---|---:|
| ADC resolution | 12 bits |
| Raw output range | `0..4095` |
| Response format | Two bytes, `[LSB, MSB]` |
| Update interval | Approximately 20 ms |
| Selectable averaging | 1, 4, 8, 16, or 24 samples |

The averaging setting controls the balance between response speed and
stability:

| Samples | Approximate time for a completely new average | Typical use |
|---:|---:|---|
| 1 | 20 ms | Fast changes |
| 4 | 80 ms | Low-latency smoothing |
| 8 | 160 ms | General monitoring |
| 16 | 320 ms | Stable ambient-light monitoring |
| 24 | 480 ms | Maximum available smoothing |

The result is a relative ADC reading, not a calibrated lux measurement.
Quantitative lux measurements require calibration in the final enclosure and
optical arrangement.

### **3.4 I2C Communication Model**

The I2C host always initiates communication. The 7-bit I2C address selects the
module, while the one-byte DDP selector identifies the requested function.
These are independent values.

![](../assets/ddp_operation.png){width=6in}

**Figure 3.2 — DDP command and response over I2C.** The host writes one DDP
selector, issues STOP, waits 2–5 ms, and then reads the documented number of
response bytes. The host acknowledges intermediate bytes and sends NACK after
the final byte.

| Communication property | Value |
|---|---|
| Factory 7-bit address | `0x26` |
| Configurable address range | `0x08..0x77` |
| I2C clock | 100 kHz to 400 kHz |
| Delay before response read | 2–5 ms; use 5 ms conservatively |
| Byte order for multi-byte values | Little endian |
| Supported response lengths | 1, 2, or 4 bytes, depending on the selected function |

The host uses the 7-bit address `0x26`. Values `0x4C` and `0x4D` are the
shifted write/read address bytes visible on the bus, not the 7-bit address used
by typical host APIs.

### **3.5 User-Accessible DDP Functions** {.section-page}

The module functions are defined by the firmware as DDP selectors. The last
column shows how the `DevLab_GT365xx` library reaches each one (Section 3.6).

| User function | DDP selector | Result | Library access |
|---|---:|---|---|
| Identify the module | `0x00` | Device ID `0x0106` | `begin()`; `deviceInfo()`, `printInfo()` |
| Read protocol version | `0x04` | DDP version 1.0 | `begin()`; `deviceInfo()`, `printInfo()` |
| Read active I2C address | `0x20` | Current 7-bit address | `protocol().getI2cAddress()` |
| Change I2C address | `0x21` | Stores and applies a new address in the valid range | `protocol().setI2cAddress()` |
| Restore factory configuration | `0x23` | Restores default configuration; reset required | Direct DDP via `protocol()` |
| Read ambient-light data | `0x60` | Latest two-byte 12-bit raw sample | `readRaw()` and the functions built on it |
| Read GT36537 sensor data | `0x80` | Same raw sample through the sensor-data namespace | Direct DDP via `protocol()` |
| Set ADC averaging | `0x62` | Selects 1, 4, 8, 16, or 24 samples | `setAveraging()` |
| Read ADC averaging | `0x63` | Returns the active averaging setting | `readAveraging()` |
| Turn `BUILTIN` off/on | `0xA0` / `0xA1` | Drives the built-in indicator LOW/HIGH | `protocol().relayOff()` / `relayOn()` |
| Pulse `BUILTIN` | `0xA2` | Starts a non-blocking timed pulse | `protocol().relayToggle()` |
| Set/read pulse time | `0xA3` / `0xA4` | Uses 1–40 units of 25 ms | `setPulseTime()` / `readPulseTime()` (in milliseconds) |

The I2C address, averaging selection, and pulse duration are retained after a
power cycle. Changing a stored value should be an occasional configuration
operation rather than part of the normal measurement loop.

For firmware compatibility with older hosts, the documented legacy aliases `0xDC` and `0xDD` map to averaging selectors `0x62` and `0x63`. The legacy ADC selectors `0x56` / `0xD8` read the high four bits and `0x57` / `0xD9` read the low byte. For new hosts, use `0x60` or `0x80` to obtain both bytes of one sample in a single response.

### **3.6 Arduino Library Functions**

The `DevLab_GT365xx` class combines two layers into single calls. DevLab
Interface manages the I2C bus: start-up, bus recovery, transactions, and the
delay before the response read. DDP provides the selectors and the device
identification. For example, `begin()` starts the bus through DevLab Interface
and then verifies the Device ID through DDP, and `readRaw()` sends selector
`0x60` and reads the two response bytes.

All functions belong to the `DevLab_GT365xx` class. Functions that return
`bool` report success, except `busReady()` and `isConnected()`, which report
state. Readings are only available after a successful `begin` call.

| Function | Description | Built on |
|---|---|---|
| `DevLab_GT365xx(wire, address, clock)` | Constructor. Defaults: `Wire`, address `0x26`, 400000 Hz | DevLab Interface and DDP objects |
| `begin()` | Starts the I2C bus on the host's default pins and verifies the GT36537 Device ID | DevLab Interface, then DDP |
| `begin(sdaPin, sclPin, clock)` | Same as `begin()`, selecting the SDA/SCL pins and I2C clock | DevLab Interface, then DDP |
| `beginRecovered(sdaPin, sclPin, timeoutUs, restart)` | Starts the bus with bus recovery before verifying the Device ID. Defaults: `timeoutUs` 20000, `restart` false | DevLab Interface, then DDP |
| `readRaw(rawValue)` | Latest 12-bit ADC reading, `0` to `4095`. Waits 2 ms between the selector and the response read | DDP selector `0x60` through DevLab Interface |
| `readPercentage(percentage)` | Raw reading as a percentage, `raw × 100 / 4095` | Library calculation on `readRaw()` |
| `readInvertRaw(invertedValue)` | Inverted 12-bit reading, `4095 − raw` | Library calculation on `readRaw()` |
| `readInvertPercentage(percentage)` | Inverted reading as a percentage | Library calculation on `readInvertRaw()` |
| `setAveraging(samples, waitForFill)` | Selects the averaging window: 1, 4, 8, 16, or 24 samples; other values return `false`. Stored by the module. With `waitForFill` true (default) it waits `samples × 20 ms` so the next reading is a full average | DDP selector `0x62`, two-step write, through DevLab Interface |
| `readAveraging(samples)` | Active averaging window | DDP selector `0x63` through DevLab Interface |
| `setPulseTime(milliseconds)` | Built-in indicator pulse time, 25 to 1000 ms in 25 ms steps; other values return `false`. Stored by the module | DDP selector `0xA3`, two-step write, through DevLab Interface |
| `readPulseTime(milliseconds)` | Stored pulse time in milliseconds | DDP selector `0xA4` through DevLab Interface |
| `busReady()` | `true` if the I2C bus was started successfully | DevLab Interface state |
| `isConnected()` | `true` if the GT36537 Device ID was verified at the configured address | DDP result |
| `deviceInfo()` | Device ID, firmware, hardware, and protocol versions, and capability bitmap read during `begin` | DDP |
| `printInfo(out)` | Prints the device information to a `Print` stream (default `Serial`) | DDP |
| `protocol()` | Access to the underlying DDP master for direct commands | DDP |
| `bus()` | Access to the underlying DevLab Interface bus object | DevLab Interface |

The inverted functions provide a reading that rises with light for the
divider shown in the Rev 1.0 schematic.

Chapter 5 describes measurement timing and the relationship between light level and ADC code.

### **3.7 Built-In Indicator**

The firmware accepts DDP `RELAY_*` compatibility commands for the built-in indicator. This board has no electromechanical relay, and the GT36537 firmware does not advertise the `RELAY` capability bit. Use the commands only if the installed firmware supports them.

The pulse duration is configurable from 25 ms to 1000 ms in 25 ms steps. A
timed pulse runs without interrupting light measurements or I2C communication.

### **3.8 Physical Interface Notes** {.section-page}

The `SIG` pad provides direct access to the analog sensor signal. A high-impedance input minimizes loading. The external ADC range must accommodate the maximum signal voltage in the application.

The PCB provides three I2C connection positions carrying `GND`, `VCC`, `SDA`,
and `SCL`: one connector is populated by default and two horizontal positions
are provided for optional 4-pin, 1.00 mm-pitch JST/Qwiic-compatible
connectors. All three positions access the same I2C bus.

The I2C connection points share signals with the controller's factory
programming and debugging interface; there is no separate user-accessible SWD
connector. Programming, debug, and reset functions are reserved for
manufacturer programming and factory diagnostics, not user firmware
replacement.

Opening the signal link isolates the ADC input. SDA and SCL remain connected to the controller. Link changes require power removal.

### **3.9 Light Signal Integration**

The GT36537 LDR and divider produce one light-dependent voltage. J2 SIG exposes it directly, while the onboard ADC and averaging window produce the DDP sample. With the Rev 1.0 divider, both readings fall as light increases. Compare the two at stable light levels before evaluating step response.

#### **3.9.1 Correlating Direct and I2C Measurements**

| Test | Direct SIG observation | I2C observation |
| --- | --- | --- |
| Stable dark and bright conditions | A high-impedance input measures both steady levels. | The settled count decreases as light increases. |
| Repeatable change in illumination | The voltage step marks the start of the response. | The averaging window determines the settling time. |
| Change in averaging setting | Verify the fixture and light are unchanged. | Compare settling and noise rather than one immediate sample. |
| Clamp or saturation check | Look for voltage near an endpoint. | Check whether counts stay near 0 or 4095 across different light levels. |
| Enclosure check | Window geometry affects the light reaching the sensor. | The final optical assembly determines the switching thresholds. |

The supply voltage, sensor orientation, averaging window and optical conditions define the measurement.

#### **3.9.2 SNS and I2C Solder Links**

Two solder links shape the signal paths. `SNS` (JP5) adds C4 to the divider output. `I2C` (JP1) connects the signal to the controller input PA2. Remove power before opening or closing either link.

| Configuration | Direct SIG | I2C implication |
| --- | --- | --- |
| Both links closed (factory) | Filtered divider voltage | The controller samples the filtered signal and DDP readings follow the light level. |
| `SNS` open | Unfiltered divider voltage; faster and noisier | DDP readings follow the light with more sample-to-sample noise. |
| `I2C` open | Available | The DDP reading no longer follows the sensor, even if the module still acknowledges on the bus. |
| Using both readouts | Common ground and a high-impedance host input | Compare settled values before comparing transient timing. |

A changing SIG voltage alongside a fixed DDP value can indicate an open ADC link. Continuity testing requires power removal.

### **3.10 Host Application Behavior**

#### **3.10.1 Polling, Averaging, and Thresholds**

The controller updates its sample approximately every 20 ms, independently of host reads. The averaging window controls response time. The polling interval controls the reporting rate.

| Application need | Averaging | Host policy |
| --- | --- | --- |
| Fast detection of light changes | 1 or 4 samples | Short windows preserve rapid changes but pass more noise. |
| General monitoring | 8 or 16 samples | The host reads at the application reporting rate. |
| Threshold switching, such as day/night | 16 or 24 samples | Use separate on and off thresholds and require the condition for several consecutive samples. |
| Reading that rises with light | Any | Use `readInvertRaw()` or `readInvertPercentage()` instead of inverting in several places. |

The switching thresholds depend on the measured counts in the final enclosure. Hysteresis separates the two switching levels.

#### **3.10.2 Handling Invalid Reads**

The library read functions return `false` when no valid sample was obtained. Only a successful transfer supplies a valid sample. A failed read must not be interpreted as a light level.

| Event | Application handling |
| --- | --- |
| Valid sample | The host updates the threshold state. |
| Invalid sample | The host logs the error and preserves the last valid value. |
| Read stream recovers | Wait for a complete averaging window before re-evaluating thresholds. |
| Repeated failures | After a limited number of retries, the host recovers the bus and verifies Device ID `0x0106`. |
| Valid sample at `0` or `4095` | An endpoint reading can indicate obstruction or saturation. |

The host records communication failures separately from light readings so that a failed transfer cannot appear as darkness.

### **3.11 Bench Verification**

#### **3.11.1 Light Response Acceptance Check**

The comparison uses the same stimulus for both paths with both solder links closed.

| Step | Stimulus | Expected result |
| --- | --- | --- |
| 1 | The host reads the DDP identity. | Device ID `0x0106` is reported at `0x26`. |
| 2 | The sensor is shaded. | `SIG` voltage and raw count settle at their highest values in the sequence. |
| 3 | The sensor receives steady room light. | Both readings fall and settle. |
| 4 | Illumination increases further. | Both readings fall further without remaining fixed at `0`. |
| 5 | The averaging window increases from 1 to 16 samples under the conditions of step 3. | Settling takes longer and sample-to-sample noise decreases. |
| 6 | Power is restored after shutdown. | Address, averaging, and pulse time are retained. |

Separate checks of the supply, signal path and DDP identity help isolate a fault.

#### **3.11.2 Diagnostic Measurements**

Each measurement pairs the optical condition with the corresponding I2C result. Timestamps reveal the effects of filtering and polling.

| Record | What to include |
| --- | --- |
| Module and host | UE0164 revision, host board, bus pins, and clock. |
| Electrical path | Supply level, common ground, `SNS` and `I2C` link states, and `SIG` measurement. |
| DDP path | Configured address, observed Device ID, firmware version, raw value, and success status. |
| Measurement settings | Averaging, poll interval, inverted or direct reading, and any host filtering or thresholds. |
| Optical conditions | Light source, distance, sensor orientation, and enclosure window. |

Chapter 5 describes the expected response during normal operation.
