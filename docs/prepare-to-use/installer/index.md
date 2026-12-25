# EX-Installer

!!! note inline end "Not needed for EX-CSB1"

    This step is not normally needed if you purchased an **EX-CSB1** as it will come with the **EX‑CommandStation** software already installed. You only need to consider this page if you want to change the default configuration.

With the exception of a **EX-CommandStation/Booster 1 Express** [EX-CSB1](../../products/ex-csb1/index.md), used solely as shipped with no accessories or options, you will need to download and install software to your **EX-CommandStation** or other **DCC-EX** products.

The options to install the software include:

- [EX-Installer](index.md) Recommended
- [VSCode/PlatformIO](../vscode-pio/index.md)
- Arduino IDE ***(Not recommended. Not supported from v5.9)***

The recommended approach is to let the process be managed by **EX-Installer** which is responsible for obtaining the relevant software and libraries, merging your custom configurations and mind-bending automations, locating the USB connection to your device,  compiling and downloading the result and showing the serial log from your device if required.

Since every layout is essentially a prototype, and there are a huge variety of hardware build combinations, it is not possible to download a pre-built firmware package from the web.

## Recommended Method

We highly recommend using **EX-Installer** to configure and install **EX-CommandStation**, **EX-IOExpander**, and **EX-Turntable** in preference to using the Arduino IDE or [VSCode/PlatformIO](../vscode-pio/index.md) for all but highly technical users. (See [alternates](#alternatives-to-the-ex-installer) below.)

**EX-Installer** is aimed to be easy to use, and also supports getting help and support by providing the mechanism to obtain log files and monitor your device which is necessary to provide sufficient information to get help.

## Warning Antivirus Software

You may need to turn off your antivirus software before you try to install, or you may be prompted to trust this executable.

Sometimes our software gets blocked by antivirus applications. If you see any errors on the installation screen, this is usually the issue.

## Download EX-Installer

[Windows x64](./download/download-win.md){ .md-button }
[macOS](./download/download-mac.md){ .md-button }
[Linux x64](./download/download-linux.md){ .md-button }

!!! note "Windows 7, Windows x32 and RaspberryPi are not supported"

    There is no support for **EX-Installer** on Windows 7, nor 32-bit operating systems such as Windows x32 or RaspberryPi OS.

!!! note "Versions from 5.9 are not supported"

     The current version of **EX-Installer** cannot be used to install the **EX-CommandStation** software from version 5.9. A new version is currently being developed to resolve this issue.  
     *The current production version, 5.6.x, is unaffected.*

## Alternatives to the EX-Installer

Experienced programmers or those wishing to develop new features or products will generally find [VSCode/PlatformIO](../vscode-pio/index.md) a more powerful and familiar option.

Methods involving downloading zip files have caused  support issues in the past, are troublesome and not recommended.

Use of the Arduino IDE is discouraged and not covered in this documentation as it a) has far less functionality than VSCode b) has limitations with respect to compiler and library options and c) is not able to be used to install the **EX-CommandStation** software from version 5.9 onwards.
