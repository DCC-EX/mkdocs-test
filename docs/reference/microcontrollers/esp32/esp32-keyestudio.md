---
hide:
  - toc
---

# Keyestudio IOT ESP32 PLUS Development Board *+* EX-8874

![Keyestudio ESP32](../../../_static/images/esp32/keyestudio-iot-esp32-plus.png){ width=30% align=right }

!!! note "Keyestudio ESP32 Beta Testing"

    Please note that the Keyestudio ESP32 board is currently in Beta testing, so this information may change at any time. If using this board, we highly recommend joining our [Discord server](/support/discord.md) and request access to the `#beta-testing` channel.

## Keyestudio IOT ESP32 PLUS Development Board

- Please report any anomalies when using the pins in the suggested custom motor defines.
- A custom motor define is required when using the **Keyestudio IOT ESP32 PLUS Development board**, as the pins are in different locations *VS* the WeMos ESP32.
- Do not be fooled by the `V` pin on the I²C header block as it is 5V, and there is no onboard level shifting of the SDA SCL pins.

## Keyestudio IOT ESP32 PLUS Development Board *VS* WeMos R1 D32

- Fewer modifications may be required.
- WiFi does not need the resistor.
- Pin locations A0, A1 can be used for current sensing.
- The default pins can be used on EX-8874.

## Incorrect IOREF voltage

![ACEBOTT IOREF](../../../_static/images/esp32/esp32-keyestudio-ioref.png){ width=15% align=left }

The pin in the IOREF location is 5V and labelled `5V` on the board.

EX-8874 requires IOREF voltage at 3.3V when used with ESP32 or other 3.3V microprocessors.

<span style="color:red">Warning:</span> Without modification the ADC inputs and I2C pins will receive up to 5V when the IOREF pin is 5V which will damage the ESP32 board and likely destroy it. ***As such it is vital that the modifications below are made.***

- Option A: The prefered work-around to the incorrect 5V pin is to modify the EX-8874, using the `3V3 IOREF Override` solder pad on the EX-8874.

- Option B: The `IOREF` pin location is labelled `5V`.  An acceptable workaround that does not require soldering is for the corresponding pin on the EX-8874 to be bent out, and the `IOREF` to be jumpered to `3V3` header on the EX-8874.

See the [Incorrect IOREF voltage page](./ioref-incorrect-voltage-fix_not_in_nav.md) for details on how to correct the IOREF voltage for this board combination.

## Missing 0.15V ADC range of the ESP32

While you will be able to drive locos without difficulties With the KeyeStudio ESP32 board + **EX-8874** motor driver, you may have difficulties reading CVs on *some* decoders.  This is due to the missing 0.15V ADC range of the ESP32.

To overcome this you may need to add a 47k resistor from A1 of the ESP32 to 3V3.

In the case of the KeyeStudio ESP32 board, with a single **EX-8874** and the PROG track on Port B, this equates to `GPIO 33`. (Or `GPIO 32` if your PROG track is on Port A.)  
Note: These are the 'sense' pins.

---

## One EX-8874

Note:

- *Keyestudio IOT ESP32 PLUS Development Board motor* defines are not included in `MotorDrivers.h`
- Do not edit `MotorDrivers.h`; a custom motor define should be added in `config.h`
- Note how the ESP32 GPIO pin numbers are used, and the Arduino pin locations are shown/commented.

Add the following lines to your `config.h` and remove any existing `#define MOTOR_SHIELD_TYPE ...` line.

```cpp
  #define EX8874_KEYES_ESP32 F("EX8874_KEYES_ESP32"), \
    new MotorDriver(25/* 3*/, 19/*12*/, UNUSED_PIN, 13/*9*/, 32/*A0*/, 1.52, 5000, 36 /*A4*/), \
    new MotorDriver(23/*11*/, 18/*13*/, UNUSED_PIN, 12/*8*/, 33/*A1*/, 1.52, 5000, 39 /*A5*/)
  #define MOTOR_SHIELD_TYPE EX8874_KEYES_ESP32
```

- When one EX-8874 motor shield is used with Keyestudio IOT ESP32 PLUS Development Board, the default EX-8874 pins are used.

|<br/>output|Current<br/>Sense|*PWM*<br/>Enable|*DIR*<br/>Signal|<br/>Brake|<br/>Fault|<br/>Notes|
|:--:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|A|32 pA0|25 p3|19 p12|13 p9|36 pA4|Default pins|
|B|33 pA1|23 p11|18 p13|12 p8|39 pA5||

### Single EX-8874 Checklist

- [ ] Cover the barrel connector on Keyestudio IOT ESP32 PLUS Development Board, as VIN power will be provided by EX-8874
- [ ] IOREF Override set to 3v3
- [ ] IOREF pin is bent *or* trace is cut *or* both
- [ ] Add the custom motor define - 4 lines in `config.h`

---

## Stacked EX-8874

- Reminder: No modifications are needed when stacking an EX-8874 on an **EX-CSB1** for 4 track outputs.
- **IOREF:** The IOREF override is also needed for the top shield. See the [Incorrect IOREF voltage page](./ioref-incorrect-voltage-fix_not_in_nav.md) for details.
- **VIN:** Refer to instructions on [cutting the VIN trace and disabling the regulator](../../../products/ex-motorshield8874/ex-motorshield8874.md/#steps-to-stack) for the top EX-8874. (See Option 1 below.)

- Stacking (2) motor shields on Keystudio ESP32 requires ***additional*** modification of the second/top shield:

    - Disabling the VIN on the top EX-8874

        - *Option 1 - Cut the traces on the top EX-8874*

            - Cut the regulator to VIN pin on the top of the PCB
            - Cut the "Regulator Enable" trace on the bottom of the board

        - *Option 2 - bend the VIN pin*

            - Bend the VIN pin of the top EX-8874 out so that it does not make contact with the lower EX-8874

    - Use of solder pad for 8 alternate pins (not the fault pins)
    - For Fault pins, bend the A4 and A5 pins on the top motor shield, so that they do not contact the lower shield
    - \^ Also for Fault pins, `io2` will need to be jumpered to `A4` on the EX-8874. `io4` will need to be jumpered to `A5` on the EX-8874.<br/>To do so, to avoid fouling with the EX-8874, the pins on the ESP32 board labeled `io2` and `io4` will either;

        - need to be bent about 45 degrees so that jumpers can be put on them, or
        - use modified jumper cables with the plastic ends removed, bent and covered with heat shrink.

  ![Bent jumper](../../../_static/images/esp32/esp32-keyestudio-bent-jumper.png){ width=15% }

See the [Stacking two motor shields on the EX-8874 page](../../../products/ex-motorshield8874/ex-motorshield8874.md#steps-to-stack) for details on how to alter the board for this combination.

### First EX-8874

|<br/>output|Current<br/>Sense|*PWM*<br/>Enable|*DIR*<br/>Signal|<br/>Brake|<br/>Fault|<br/>Notes|
|:--:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|A|32 pA0|25 p3|19 p12|13 p9|36 pA4|Default pins|
|B|33 pA1|23 p11|18 p13|12 p8|39 pA5||

### Second EX-8874

|<br/>output|Current<br/>Sense|*PWM*<br/>Enable|*DIR*<br/>Signal|<br/>Brake|<br/><span style="color:red">Fault|<br/>Notes|
|:--:|:-----:|:-----:|:-----:|:-----:|:-----:|:-------------:|
|C|34 pA2|26 p2|5 p10|14 p7|<span style="color:red">2 </span><span style="color:red">pA4</span>|use alternates for 8 pins|
|D|35 pA3|16 p5|17 p4|27 p6|<span style="color:red">4 </span><span style="color:red">pA5</span>|<span style="color:red">Bend</span> & <span style="color:red">jumper</span>. See notes|

- A custom motor define will be needed in `config.h`

```cpp
  #define EX8874X2_KEYES_ESP32 F("EX8874X2_KEYES_ESP32"), \
    new MotorDriver(25/* 3*/, 19/*12*/, UNUSED_PIN, 13/*9*/, 32/*A0*/, 1.52, 5000, 36/*A4*/), \
    new MotorDriver(23/*11*/, 18/*13*/, UNUSED_PIN, 12/*8*/, 33/*A1*/, 1.52, 5000, 39/*A5*/), \
    new MotorDriver(26/* 2*/,  5/*10*/, UNUSED_PIN, 14/*7*/, 34/*A4*/, 1.52, 5000, 2 /*A4*/), \
    new MotorDriver(16/* 5*/, 17/* 4*/, UNUSED_PIN, 27/*6*/, 35/*A5*/, 1.52, 5000, 4 /*A5*/)
  #define MOTOR_SHIELD_TYPE EX8874X2_KEYES_ESP32
```

### Stacked EX-8874 Checklist

- [ ] Cover the barrel connector on Keyestudio IOT ESP32 PLUS Development Board, as VIN power will be provided by one EX-8874
- [ ] IOREF Override set to 3v3 on **both** EX-8874 boards
- [ ] IOREF pin is bent out *or* trace is cut on **both** EX-8874 boards
- [ ] VIN trace & regulator cut *or* bend the VIN pin out on **top** EX-8874
- [ ] Alternate pins enabled via solder pads on **top** EX-8874
- [ ] A4 and A5 pins on the **top** EX-8874 bent out
- [ ] Jumpers added from GPIO 2 and 4 to A4 and A5 on **top** EX-8874
- [ ] Add the custom motor define - 6 lines in config.h
- [ ] If a PROG track is required, 47k resistor has been added.

<style>
.md-typeset table td,
.md-typeset table th {
    font-size: smaller !important;
    padding-top: 6px !important;
    padding-bottom: 6px !important;
    padding-left: 2px !important;
    padding-right: 2px !important;
    line-height: 110% !important;
    font-family: 'Roboto Condensed', sans-serif !important;
 }
</style>
