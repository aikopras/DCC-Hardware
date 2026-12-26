# DCC-Formsignal Decoder Board - Errata #

### V1.0 (July 2025): motor powered while the processor starts (R102) - solved in V1.1 ###
The ENABLE# input of the A4988 is active low. On the V1.0 board R102 (100 kOhm) connects ENABLE# to GND. The motor is therefore powered as long as the processor does not control this pin: continuously if the processor has not been programmed yet, and at least 0.3 seconds after each start.

Measured with a motor, at 15 V DC: 33 mA for a V1.0 board without firmware, 18 mA for a board with firmware that is idle.

In V1.1 R102 is connected to 5 V. The value has not changed, and the same firmware can be used for both versions. V1.0 boards can be used without modification.

### V1.0 and V1.1: no resistor at the ENABLE pad ###
The ENABLE pad for the external A4988 module (second motor) has no pull-up resistor, so the second motor may be powered while the processor starts. This can be avoided with a pull-up resistor between ENABLE and 5 V at the external module. Its value depends on the module, which may have its own pull-down resistor.
