# Microcontroller Boards - Overview

## Current list of Microcontrollers

<!-- ==TODO== LOW - change the references on this page/section from the Arduino IDE to VSC/PIO as it will not be possible to compile with the IDE after v5.9-->

**EX-CommandStation** currently is designed for Atmel AVR based Arduino and compatible microcontrollers, some ESP32 based boards and the STM32 Nucleo based boards. Out of the box, it is compatible with the following boards:

* [EX-CSB1](../../products/ex-csb1/index.md)
* [ESP32-WROOM](./esp32/index.md)
* [STM32 Nucleo](./nucleo/nucleo-drivers.md)
* Arduino [Mega2560](../../diy/mega-easy.md) - No longer recommended, but still supported. Only older versions of the EX-CommandStation can be installed on it (prior to version 6.0)[^10]
* Arduino [Mega+WiFi](https://dcc-ex.com/legacy-docs/reference/hardware/microcontrollers/wifi-mega.html) - Not Recommended. [Refer to the legacy documentation](https://dcc-ex.com/legacy-docs/reference/hardware/microcontrollers/wifi-mega.html)[^10]

Note that the Arduino UNO is no longer supported, though older versions of the **EX-CommandStation** can still be installed on it.

## Choosing a microcontroller

With a number of microcontrollers to choose from, how do you know which is the best for your needs?

We've compiled this simple summary table to help with this:

<style>
.md-typeset .md-typeset__scrollwrap {
    overflow-x: auto !important;
    overflow-y: visible !important;
}

.md-typeset__scrollwrap table {
    display: table !important;
    table-layout: fixed !important;
    width: 100% !important;
    border-collapse: separate !important;
    border-spacing: 0 !important;
}

.md-typeset__scrollwrap th:first-child,
.md-typeset__scrollwrap td:first-child,
.md-typeset table tr th:first-child,
.md-typeset table tr td:first-child {
    position: sticky;
    left: 0;
    z-index: 3; /* Keeps the column on top of the scrolling content */
    background: var(--md-default-bg-color--light);
}

.md-typeset__scrollwrap th:nth-child(13),
.md-typeset__scrollwrap td:nth-child(13),
.md-typeset__scrollwrap th:first-child,
.md-typeset__scrollwrap td:first-child {
    width: 100px !important;
}

.md-typeset table td,
.md-typeset table th {
    font-size: smaller !important;
    padding-top: 2px !important;
    padding-bottom: 2px !important;
    padding-left: 2px !important;
    padding-right: 2px !important;
    line-height: 110% !important;
    font-family: 'Roboto Condensed', sans-serif !important;
 }
</style>

| Type / Brand | Recommended | Supported | Level | Shield[^9] | HAL/I2C | EEPROM | EX-RAIL<br/>Support | Track Manager<br/>Support | D C<br/>Sup-<br/>port | WiFi | WiFi no.<br/> Connections[^6] | Comments / Notes |
| -- | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :--: | :-- |
| [EX-CSB1](../../products/ex-csb1/index.md) | Yes | Yes | Easy | Mega | Yes | No | Yes | Yes | Yes | Yes | ~11 | This is our stable, well supported platform |
| [ESP32-WROOM](./esp32/index.md) | Yes | Yes | Complex | UNO | Yes [^4] | No | Yes | Yes | Yes [^2] | Yes | ~11 | Inexpensive and includes both WiFi and Bluetooth connectivity, limited in I/O pins. Most require hardware modifications to work. |
| [STM32 Nucleo](./nucleo/nucleo-drivers.md) | Yes | Yes | Complex | UNO | Yes | No | Yes | Yes | Yes [^2] [^3] | Yes [^1] [^3] | 4 | Lots of memory and 32 bit architecture, still in the convenient Uno form factor but with more I/O pins |
| Arduino [Mega2560](../../diy/mega-easy.md) | Yes | Yes[^10] | Intermediate | UNO | Yes | Yes | Yes | Yes | Yes [^2] | yes [^1] | 4 | Stable, supported platform[^10] |
| Arduino [Mega+WiFi](https://dcc-ex.com/legacy-docs/reference/hardware/microcontrollers/wifi-mega.html) | No [^5] | Yes[^10] | Intermediate | Mega | Yes | Yes | Yes | Yes | Yes [^2] | Yes | 4 | Stable, supported platform[^10], but with WiFi on board, but beware quality issues |

!!! NOTE "Arduino Mega and Mega+WiFi"

     **EX-CommandStation** from version 5.9 cannot be installed on an Arduino Mega.  
     Version 5.6.x are the last version that will work reliably on the Arduino Mega.  Those versions will continue to be supported and receive bug fixes as needed, but the Arduino Mega will not receive any new features.

[^1]: Requires an additional [WiFi shield](../hardware/wifi-boards/index.md)
[^2]: Requires a supported motor driver that supports [TrackManager](../../enhance/trackmanager/index.md)
[^3]: Features and support in Beta testing can and will change regularly, be sure to keep up to date with developments on our [Discord server](https://discord.gg/y2sB4Fp)
[^4]: HAL/I2C connectivity is only available via the blocking Arduino Wire library at present
[^5]: While the Mega+WiFi boards seem like a good option and are based on our well-known, stable Mega2560 platform, there are many reports of quality issues with these, so buyer beware, and use of these is not recommended
[^6]: Number of *direct* WiFi connections.  If connected via JMRI, more are are supported
[^9]: If the board supports stackable shields.  UNO, Mega = Supports both Uno/Mega shields, - = no shield format
[^10]: Will continue to be supported, but will no longer receive software updates from version 6.0 other than bug fixes

## Will you support other microcontrollers in the future?

New microcontrollers are constantly being developed and released, and we continue to monitor those to see if they are beneficial for our users.

Right now, however, we have a good selection of microcontrollers with the Mega2560 and the newer generation ESP32 and STMicroelectronics Nucleo, so we're not looking to add more in the immediate future.

Note the Arduino Giga and Arduino Uno R4 are still not on our roadmap and probably will never be.

## Notes on 3.3V vs 5V microcontrollers

It's important to note that the newer generations of microcontrollers almost always operate at 3.3 volts rather than 5 volts.

### Digital IO

For some, like the STM32F4xx range, this is largely a non-issue as many of their digital I/O pins are designed to be 5V tolerant, meaning your existing digital sensors, serial devices, and I2C devices running at 5V are expected to be compatible. Outputs may need further consideration though, as while a "high" signal at 3.3V will trigger most 5V input logic devices, in some rare instances it can potentially not provide a high enough voltage. Using level shifters for digital outputs will resolve these issues, and if you want an extra layer of caution, you can use level shifters for the digital inputs as well.

For others that are not 5V tolerant, such as the ESP32, connecting accessories with 5V outputs to the ESP32's input **will** cause damage to the microcontroller. Therefore, for ESP32 and similar 3.3V-only microcontrollers digital input level shifters is **mandatory**. For digital outputs from 3.3V microcontrollers you may find most accessories with 5V inputs will accept 3.3V as a correct "logic 1".

### Analog IO

However, **ALL** 3.3V microcontrollers require analog inputs to be restricted to no more than 3.3V. This means only some Motor Driver boards are compatible unmodified with 3.3V microcontrollers to read output current. For the moment we recommend the genuine Arduino Motor Driver R3, and only the R3 version of it. Motor Drivers such as the Deek Robot can be modified readily enough. We will document this, but in the meantime ask on the Discord server.

!!! note "Some devices are already 3.3v"

    Some devices such as the ESP01 WiFi board and HC05/06 Bluetooth boards are already 3.3V devices, so if you have set these up with level shifters, the level shifters will no longer be required when using 3.3V microcontrollers.

## Boards for which support has been discontinued

These boards were previously supported, but current versions of the **EX-CommandStation** software no longer do.

You can still flash these boards with older versions of the **EX-CommandStation** software if you so wish.

* Arduino UNO
* SMD21
* Nano Every
* Teensy

## Boards that *will NOT work*

**WAVGAT Uno clone** - This board is NOT 100% Uno compatible. It uses a LGT8F328P processor from a company in China called "Logic Green". It has no EEPROM and requires a bit of configuration in the Arduino IDE to get it to be seen correctly and compile sketches. It is, however, a good board for developing other applications on because it can be switched to run at 32mHz instead of 16. It also has 12 bit analog pins instead of 10 bit. That means higher resolution readings, 0-4096 instead of 0-1024. It could potentially work as a Command Station with more testing and some code changes, but we will leave that to someone else to attempt. Various other microcontrollers offer more memory, more serial ports and more GPIO pins and are just a better way to go for the future.

**Arduino Uno R4** - Despite the name, this is not simply a new release of the tried and true Arduino Uno platform, and is a major redesign using a totally different CPU architecture and is expensive.

**Arduino Giga** - Like the above Uno R4, this is not just an enhanced version of our recommended Arduino Mega2560 but rather an entirely new (and also very expensive) board that just happens to share the same footprint.
