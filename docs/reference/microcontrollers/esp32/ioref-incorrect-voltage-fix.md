---
hide:
  - toc
---

# Incorrect IOREF voltage for 3.3v Microcontrollers with the EX-8874

![ACEBOTT IOREF](../../../_static/images/esp32/esp32-keyestudio-ioref.png){ width=15% }

<span style="color:red">**Warning:**</span> For the 3.3V microcontrollers such as the ESP32 boards, if the IOREF voltage is not correct the ADC inputs will receive up to 5V when the IOREF pin is 5V which will damage the board and likely destroy it.

***As such it is vital that the modifications below are made.***

There are two options for correcting this issue, explained in detail below:

- [Option A](#option-a---3v3-ioref-override-pad-changes-recommended) - 3V3 IOREF Override pad changes on the **EX-8874**
- [Option B](#option-b---bend--jumper-acceptable-solution) - Bend the IOREF pin + Jumper the 3v3 pin the IOREF on the **EX-8874**

Reminder: These modifications are *not* needed when installing a single **EX-8874** on an **EX-CSB1**.

----

## Option A - 3V3 IOREF Override pad changes (Recommended)

![EX-8874 IOREF](../../../_static/images/esp32/ioref-override.png){ width=22% } ![EX-8874 IOREF](../../../_static/images/esp32/esp32-keyestudio-bent-pin.png){ width=25% }

- The preferred work-around for the incorrect `IOREF`/`5V` pin is to modify the **EX-8874**, using the **3V3 IOREF Override** solder pad on the **EX-8874**.
- When using the 3V3 IOREF Override:

    1. Bend the IOREF pin out, <br/> *or*

    2. Confirm that the trace connecting the 5v pad is completely cut. (The red line in the image.) Scratch it with a blade till there is no contact between the two pads and check with a multimeter. Then solder from the center pad to the 3.3v pad. <br/> *or*
    3. Both the above, to be really sure

Double check that that you have it correct by checking wth a multimeter on the EX-8874 before you connect it to the microcontroller (ESP32) board:

- [ ] There should be an open circuit between the IOREF pin and the GND pin on the I2C pins
- [ ] There should be an open circuit between the other `5v` pin (beside the two GND pins) and the `Vdd` pin on the I²C pins
- [ ] There should be a closed circuit between the `3.3v` pin and the Vdd pin on the I2C pins

----

## Option B - bend + Jumper (Acceptable solution)

This is an alternate approach for the **EX-8874**.

*This option does not require soldering.*

![EX-8874 IOREF](../../../_static/images/esp32/ioref-to-3v3-jumper.png){ width=15%}  ![EX-8874 IOREF](../../../_static/images/esp32/ioref-to-3v3-jumper2.png){ width=300px }

- Locate the IOREF pin. (On many clone boards it will be labelled `5V` or `+5V`) and bend the corresponding pin on the **EX-8874** out.
- Add a jumper from the `3V3` pin to the `IOREF` pin on the EX-8874.

Double check that that you have it correct by checking wth a multimeter on the EX-8874 before you connect it to the microcontroller (ESP32) board:

- [ ] There should be an open circuit between the IOREF pin and the GND pin on the I2C pins
- [ ] There should be an open circuit between the other `5v` pin (beside the two GND pins) and the `Vdd` pin on the I²C pins
- [ ] There should be a closed circuit between the `3.3v` pin and the Vdd pin on the I2C pins
