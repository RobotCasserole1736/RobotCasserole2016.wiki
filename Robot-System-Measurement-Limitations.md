# Introduction

There are some limitations on what sort of electrical measurements can be made from various components. CTR electronics provided us with details on the limits of what is measured, and what is transferred over CAN:

### PDP Vbus

Sampling: The Bus Voltage sampling in PDP is typically accurate within 100mV.  

Reporting: It's resolution, as reported over CANBus, is 50mv with a max of 16V and min of 4V. It's reported on the CANBus every 25ms.

### PDP Current

Sampling: The current per channel is sampled in PDP accurate within 1amp with a noise floor of about ~3A and a max sampling of 100A.  

Reporting: It's resolution, as reported over CANBus, is 125mA (it is a 7.3 fixed point value in amps).

Also you could consider using Talon SRXs for additional voltage and current feedback.  Knowing the voltage measured at the Talon vs the upstream voltage measured at the PDP can give you a sense of how much series resistance there is in between (could be a good way to detect bad contacts).

### SRX Vbus

Same as PDP but is reported every 20ms.  The report period can be changed on the fly (down to 1ms if you can spare the CANbus bandwidth).  Next season Talon firmware also supports voltage-compensation mode so when you ask for say 8.0 V, the Talon will change it's duty cycle based on battery voltage to keep 8.0V output constant.

### SRX Current

A bit more accurate than PDP as PDP uses copper shunts, whereas SRX uses an actual current-sense resistor.  Also SRX will support current closed-loop next season (will be releasing a new software release manual in the next few days).
Reported every 120ms but the report period can be changed on the fly (down to 1ms if you can spare the CANbus bandwidth).