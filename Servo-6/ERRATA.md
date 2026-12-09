# Servo-6 Decoder Board - Errata #
Known issues of V2.3 (December 2025). Background and measurements can be found on the [power supply page](https://github.com/aikopras/AVR-Servo/blob/main/extras/PowerSupply.md) of the AVR-Servo software.

### 1. Load switches (LPW5209AB5F) ###
Each servo output has a LPW5209AB5F load switch (U112, U122, U132, U142, U152, U162) that switches the servo power on and off.

On the servo-3 board, which uses the same load switch, the decoder sometimes reset while an Uhlenbrock (81420) or Weinert (Mein Antrieb) servo was moving. This only happened if the servo power was switched off between movements. The problem has not been seen on the servo-6 board, but since the same load switch is used, it can not be excluded.

The problem can be avoided in two ways:
- Do not switch the servo power off between movements. In the AVR-Servo software this is set per servo type:
  - Generic servo (ServoType 0): set the PowerWhenIdle CV to 1.
  - Uhlenbrock / Weinert (ServoType 1): determined by POWER_WHEN_IDLE in hardware.h. For the servo-6 board this is 0 (power off between movements).
- Put a small external board between the decoder and the servo: a Schottky diode in series with the +5 V line, followed by a 470 uF and a 100 nF capacitor.

A future revision of the board may replace the load switches by MOSFETs.

### 2. Current limit of the load switches (R112, R122, R132, R142, R152, R162) ###
The current limit of each load switch is set by its ISET resistor: I ≈ 6.8 kΩ / R. With the 10 kΩ on this board, the limit is approximately 680 mA. An Uhlenbrock servo draws approximately 0.58 A during the whole movement, which leaves little margin. If the current limit is reached, the decoder may reset.

Recommendation: replace these resistors by 4.7 kΩ (approximately 1.45 A) or 3.9 kΩ (approximately 1.74 A).
