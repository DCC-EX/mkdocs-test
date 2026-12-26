---
hide:
  - toc
---

# ACEBOTT + EX-8874

!!! note "ACEBOTT Beta Testing"

    Please note that the ACEBOTT board is currently in Beta testing, so this information may change at any time. If using this board, we highly recommend joining our [Discord server](/support/discord.md) and request access to the `#beta-testing` channel.

![ACEBOTT ESP32](../../../_static/images/esp32/esp32-acebott.png){ width=200px align=right }

## ACEBOTT ESP32 Max v1.0

- Limited testing has been done with this board.
- Please report any anomalies when using the pins in the suggested custom motor defines.
- A custom motor define is required when using the ACEBOTT ESP32 board, as the pins are in different locations vs. the WeMos ESP32.
- There is another version of the ACEBOTT ESP32 which has not been tested.  ACEBOTT focus is on STEM education kits and robotics; uncertain if their quality is better than the WeMos boards, but recent prices are comparable.
- Do not be fooled by the 5V pin on the I2C header block; there is no onboard level shifting.

## ACEBOTT vs. WeMos R1 D32

- Fewer modifications may be required.
- WiFi does not need the resistor.
- Pin locations A0, A1 can be used for current sensing.
- Default pins can be used on **EX-8874**.

![ACEBOTT IOREF](../../../_static/images/esp32/esp32-acebott-ioref.png){ width=10% align=right }
![EX8874 IOREF](../../..//_static/images/esp32/ioref-override.png){ width=25% align=right }

## Incorrect IOREF voltage

The **EX-8874** requires IOREF voltage at 3.3V when used with ESP32 or other 3.3V microprocessors.

<span style="color:red">**Warning:**</span> Without modification the ADC inputs and I2C pins will receive up to 5V when the IOREF pin is 5V which will damage the ESP32 board and likely destroy it. ***As such it is vital that the modifications below are made.***

- The IOREF pin location has the 5V pin.  If the pin on the **EX-8874** is bent, the IOREF could be jumpered to 3V3 pin on the **EX-8874**.
- The preferable work-around to the incorrect 5V pin is to modify the **EX-8874**, using the **3V3 IOREF Override** solder pad on the **EX-8874**. If voltage is not correct, the ADC inputs will receive up to 5V when the IOREF pin is 5V.
- When using the 3V3 IOREF Override, bend the IOREF pin or confirm that the trace connecting the pin is completely cut.

See the [Incorrect IOREF voltage page](./ioref-incorrect-voltage-fix.md) for details on how to correct the IOREF voltage for this board combination.

## Missing 0.15V ADC range of the ESP32

While you will be able to drive locos without difficulties With the ACEBOTT board + **EX-8874** motor driver, you may have difficulties reading CVs on *some* decoders.  This is due to the missing 0.15V ADC range of the ESP32.

To overcome this you may need to add a 47k resistor from A1 of the ESP32 to 3V3.

In the case of the ACEBOTT board, with a single **EX-8874** and the PROG track on Port B, this equates to `GPIO 33`. (Or `GPIO 32` if your PROG track is on Port A.)  
Note: These are the 'sense' pins.

---

## One EX-8874

- ACEBOTT ESP32 motor defines are not included in MotorDrivers.h
- Do not edit MotorDrivers.h; a custom motor define should be added in config.h
- Note how the ESP32 GPIO pin numbers are used, and the Arduino pin locations are shown/commented.

```cpp
  #define EX8874_ACEBOTT_ESP32 F("EX8874_ACEBOTT_ESP32"), \
    new MotorDriver(26/* 3*/, 16/*12*/, UNUSED_PIN, 19/*9*/, 32/*A0*/, 1.52, 5000, 36/*A4*/), \
    new MotorDriver(17/*11*/,  5/*13*/, UNUSED_PIN, 23/*8*/, 33/*A1*/, 1.52, 5000, 39/*A5*/)
  #define MOTOR_SHIELD_TYPE EX8874_ACEBOTT_ESP32
```

- When one EX-8874 motor shield is used with ACEBOTT ESP32 Max v1.0, the default EX-8874 pins are used.

<!-- &nbsp; &nbsp; &nbsp; &nbsp;![ACEBOTT table](../../../_static/images/esp32/acebott-ex8874-x1b.png){ width=80% } -->

|<br/>output|Current<br/>Sense|*PWM*<br/>Enable|*DIR*<br/>Signal|<br/>Brake|<br/>Fault|<br/>Notes|
|:--:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|A|32 pA0|26 p3|16 p12|19 p9|36 pA4|Default EX-8874 pins|
|B|33 pA1|17 p11|5 p13|23 p8|39 pA5||

### Single EX-8874 Checklist

- [ ] Cover the barrel connector on ACEBOTT ESP32, as VIN power will be provided by EX-8874
- [ ] IOREF Override set to 3v3
- [ ] Confirm that IOREF pin is bent or trace is cut
- [ ] Add the custom motor define - 4 lines in config.h

---

## Stacked EX-8874

- Reminder: No modifications are needed when installing EX8874 for 4 track outputs on EX-CSB1.
- **IOREF:** The IOREF override is also needed for the top shield.
- **VIN:** Refer to instructions on [cutting the VIN trace and disabling the regulator](../../../products/ex-motorshield8874/ex-motorshield8874.md/#steps-to-stack) for the top shield.

- Stacking motor shields on ACEBOTT ESP32 requires
    a. use of solder pad for 8 alternate pins
    b. for Fault pins, bend A4 and A5 pins and jumper to the GPIO headers

<!-- &nbsp; &nbsp; &nbsp; &nbsp;![ACEBOTT table](../../../_static/images/esp32/acebott-ex8874-x2b.png){ width=80% } -->

### First EX-8874

|<br/>output|Current<br/>Sense|*PWM*<br/>Enable|*DIR*<br/>Signal|<br/>Brake|<br/>Fault|<br/>Notes|
|:--:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|A|32 pA0|26 p3|16 p12|19 p9|36 pA4|Default pins|
|B|33 pA1|17 p11|5 p13|23 p8|39 pA5||

### Second EX-8874

|<br/>output|Current<br/>Sense|*PWM*<br/>Enable|*DIR*<br/>Signal|<br/>Brake|<br/><span style="color:red">Fault|<br/>Notes|
|:--:|:-----:|:-----:|:-----:|:-----:|:-----:|:-------------:|
|C|34 pA2|27 p2|18 p10|12 p7|<span style="color:red">2 </span><span style="color:red">pA4</span>|use alternates for 8 pins|
|D|35 pA3|14 p5|25 p4|13 p6|<span style="color:red">4 </span><span style="color:red">pA5</span>|<span style="color:red">Bend</span> & <span style="color:red">jumper</span>. odd Jumpers|

- A custom motor define will be needed in config.h

```cpp
  #define EX8874X2_ACEBOTT_ESP32 F("EX8874X2_ACEBOTT_ESP32"), \
    new MotorDriver(26/* 3*/, 16/*12*/, UNUSED_PIN, 19/*9*/, 32/*A0*/, 1.52, 5000, 36/*A4*/), \
    new MotorDriver(17/*11*/,  5/*13*/, UNUSED_PIN, 23/*8*/, 33/*A1*/, 1.52, 5000, 39/*A5*/), \
    new MotorDriver(27/* 2*/, 18/*10*/, UNUSED_PIN, 12/*7*/, 34/*A4*/, 1.52, 5000, 2 /*A4*/), \
    new MotorDriver(14/* 5*/, 25/* 4*/, UNUSED_PIN, 13/*6*/, 35/*A5*/, 1.52, 5000, 4 /*A5*/)
  #define MOTOR_SHIELD_TYPE EX8874X2_ACEBOTT_ESP32
```

### Stacked EX-8874 Checklist

- [ ] Cover the barrel connector on WeMos R1 D32, as VIN power will be provided by one EX-8874
- [ ] IOREF Override set to 3v3 on both EX-8874 boards
- [ ] Confirm that IOREF pin is bent or trace is cut
- [ ] VIN trace cut and regulator disabled on top EX-8874
- [ ] Alternate pins enabled via solder pads
- [ ] Jumpers added for GPIO 2 and 4
- [ ] Add the custom motor define - 6 lines in config.h
- [ ] If a PROG track is required, 47k resistor has been added.

<!-- ==TODO== LOW - Stacked EX-8874 Checklist. Why is this a TODO? -->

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
