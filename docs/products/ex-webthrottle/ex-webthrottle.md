# EX-WebThrottle - User Guide

![EX-WebThrottle Logo](../../_static/images/logos/product-logo-ex-webthrottle-only-light.png){ .off-glb .only-light width=400px align=right }
![EX-WebThrottle Logo](../../_static/images/logos/product-logo-ex-webthrottle-only-dark.png){ .off-glb .only-dark width=400px align=right }

[Run EX&#8209;WebThrottle Now](https://dcc-ex.com/WebThrottle-EX/){ .md-button .md-button--primary }

**EX‑WebThrottle** is a throttle (controller) that can connect to the **EX-CommandStation** directly through the USB port of a computer

For a video on how to install and use **EX-WebThrottle** [see here](https://youtu.be/BkgsEOjxWaU?si=Sm9e4o_jp4FXqFO3).

## What you need to run EX-WebThrottle

* Chromium-Based Browser version 89 or above (March 2021)
  (Chrome, Opera, Edge)

You don't need anything else to test it out and to run in emulator mode, just run it and play. To use it to run real trains you will need:

* An **EX-CSB1**, <br/> or
* DIY **EX-CommandStation** based on a Arduino Mega, Arduino UNO, or other compatible microcontroller with a compatible Motor Shield
* Plus the **EX-CommandStation** software already loaded

## Getting started

Note: If you don't have your hardware yet or just want to play with the throttle and see commands being sent to the log window, you can skip the part about connecting your **EX-CommandStation**.

Make sure you are using **Chrome** version 89 or above (check the menu, help, about screen) or a compatible web browser. (See above)

To get started, connect your **EX-CommandStation** to a computer that has a USB port and which has a compatible browser installed. Use a USB serial cable from your computer to the USB connector on the **EX-CommandStation**. Power everything up and put a loco on the MAIN track.

## Run or Install EX-WebThrottle

You have an option for how you would like to run **EX-WebThrottle**, from the cloud or installed locally on your machine. We recommend using it from the cloud but the choice is yours.

## Run it now (Run from the cloud)

Just click the 'Run Ex-WebThrottle Now' button below and you will load a web page from our server that will run the web throttle on your computer. You can connect it to the **EX-CommandStation** or just run it in emulator mode where you don't have to have any hardware. Please read the requirements above for what you need in order to run **EX-CommandStation** in your browser. If you want to remember the link to run the throttle, it is [https://dcc-ex.github.io/WebThrottle-EX](https://dcc-ex.github.io/WebThrottle-EX).

[Run EX&#8209;WebThrottle Now](https://dcc-ex.com/WebThrottle-EX/){ .md-button .md-button--primary }

## Download

**EX-WebThrottle** is also a Progressive Web App (PWA). That means you can install it on your computer and run it right from your start menu! If you go into the **EX-WebThrottle** settings panel (click the 3 line, or 3 dot, "hamburger menu" at the top left), you will find a "Settings" menu. Click on "Apps" and then select "Install as an App". You can now work offline and always find **EX-WebThrottle** with your other Apps!

*Note: We recommend using the version hosted on our servers as this will auto-update whenever we release a new update!*

This will install all the files to run locally on your machine. You won't need an internet connection to run the software. Just download the latest zip file from the link below and extract it to any folder you have run permission on. Then click on the index.html file to launch the throttle in your browser. Create a shortcut to it on your desktop so you can launch it more easily.

[Download](https://github.com/DCC-EX/WebThrottle-EX/releases>)

----

![EX-WebThrottle - Menu](../../_static/images/ex-webthrottle/menu.png){: align=right width=30%}

## Operation

**EX-WebThrottle** has a number of pages which you can switch between using the hamburger menu button (three horizontal bars) on the top left of the screen, or direct icon buttons at the top of the screen.

* [Throttle](#throttle) *(the default page)*
* [CV Programmer](#cv-programming)
* [Routes/Automation](#routesautomation)
* [Turnouts/Points](#turnoutspoints)
* [WiFi configuration (EX-CSB1 or ESP32 ONLY. v5.7.0+ ONLY)](#wifi-configuration-ex-csb1-or-esp32-only-v570-only)
* [Locomotives](#locomotives) (local)
* [Function Maps](#function-maps) (local)
* [Settings](#settings)

----

## Throttle

![EX-WebThrottle](../../_static/images/ex-webthrottle/ex-webthrottle.png){: align=right width=40%}

To use the program to connect to your **EX-CommandStation** leave the ``Serial`` dropdown as is.

(See the [Emulator section](#emulator) below if you wish to use the "emulator mode". )

![EX-WebThrottle - Connect button](../../_static/images/ex-webthrottle/connect-button.png){: width=50%}

Next, click on the ``Connect EX-CS`` button.

When using the serial connection, if the program finds any compatible devices, it will open a popup a window showing you a selection. It may show a line at the top such as "Arduino Mega 2560 (COM3)". Your com port may vary. Click on your board to select it and then click the ``Connect EX-CS`` button.

You should then be connected to the **EX-CommandStation** and should see the response from the **EX-CommandStation** in the log textbox of the debug console at the bottom of the throttle window. Make sure your debug console is open. If it isn't, use the `Debug Console` slider button in the lower lower right to open it.

When the **EX-CommandStation** is ready to use you should see ``[i] EX-CommandStation is READY`` appear in the log.

Now you are ready to run trains! Place your loco on the track and click the `Power` slider button to turn on power to your track (if not already on). You should see LEDs on your Motor Driver and an indication that your loco has power.

**Note:** Make sure you place the loco on the *MAIN* track, **not** the PROG track. Check your wiring. By default, on an **EX-CSB1** or a Motor Driver, Motor Output "A" should connect to your MAIN track (your layout) and "B" to the PROG track (a separate programming track).

![EX-WebThrottle](../../_static/images/ex-webthrottle/loco-id.png){: align=right width=50%}

Next go to the `Loco ID` textbox and enter the DCC Address of your loco and press the ``Acquire`` (right arrow in a circle) button.

You should now have full control over your loco.

![EX-WebThrottle - Speed and Direction](../../_static/images/ex-webthrottle/speed-and-direction-controls.png){: align=right width=40%}

In the throttle control area, to the left of the function buttons, are vertical controls to control direction. The up arrow selects forward, the square button is stop and the down arrow is reverse.

All the function buttons should be working, so you can play with the headlight, horn and bell and any other function assigned to a function button. The commands being sent to the **EX-CommandStation** and its responses will display in the log window if it is open.

The circular control or vertical slider (chosen by the throttle select slider) can be moved by clicking and holding down the mouse button and dragging, clicking at a spot where you want the throttle to move, or clicking the ``+`` and ``-`` buttons.

----

### Issuing Direct Commands

![EX-WebThrottle - Direct commands](../../_static/images/ex-webthrottle/direct-commands.png){: align=right width=50%}

Once you are connected, you can also send commands directly to the **EX-CommandStation**.

e.g. You can send the ``<s>`` command in the "direct command" textbox to get status information from your **EX-CommandStation**. To do this just enter ``s`` (without the quotes) and press the `Send` button. <br/> You should see ``<iDCC-EX...>`` returned in the log window with your version, type of Arduino, type of motor driver, and some other information.

You can send any **DCC-EX** Native command in this way.

----

### Emulator

To use the program in to emulate an **EX-CommandStation**, without actually connecting to a real one, click on the ``Serial`` dropdown button and select ``Emulator`` to run in emulator mode, then follow to instructions above from ``Connect``.

*Note: Not all EX-CommandStation functions are fully supported in the emulator. This means that although the software works, not all the responses will be shown in the debug console.*

----

## Routes/Automation

![EX-WebThrottle - Routes/Automation](../../_static/images/ex-webthrottle/routes-automation.png){: align=right width=40%}

Once connected to a **EX-CommandStation**, The **Routes/Automation** page allows you to activate any of the Routes or Automations that have been stored in your **EX-CommandStation**, if any.

Clicking the `Set` button on a Route/Automation will activate it.

<div style="clear: both;"></div>

----

## Turnouts/Points

![EX-WebThrottle - Turnouts/Points](../../_static/images/ex-webthrottle/turnouts.png){: align=right width=40%}

Once connected to a **EX-CommandStation**, The **Turnouts/Points** page allows you to throw or close any of the Turnouts/Points that have been stored in your **EX-CommandStation**, if any.

Clicking either the `Throw` or `Close` buttons on a Turnout/Point will change it.

<div style="clear: both;"></div>

----

## CV Programmer

![EX-WebThrottle - CV Programmer](../../_static/images/ex-webthrottle/cv-programmer.png){: align=right width=40%}

The **CV Programmer** page allows you to read and write CVs (including the DCC address) from/to a decoder on the PROG Track.

Note you must first connect to the **EX-CommandStation** from the **Throttle** page before you can use these features.

### Decoder Address

To read a decoder address, place your loco on the PROG track and press `Read Address`.  If Successful, the Address will be loaded in the ``DCC Address`` Field.  If unsuccessful, a message to that effect will appear in the log.

To write a decoder address, place you loco on the PROG track, enter the desired address into the ``DCC Address`` field and press `Write Address`.  If Successful or unsuccessful, a message to that effect will appear in the log.

### CV Programming

To read a CV, place your loco on the **PROG** track and press `Read CV`.  If Successful, the Value of the CV will be loaded in the ``CV Value`` field.  If unsuccessful, a message to that effect will appear in the log.

To write a decoder address, place you loco on the **PROG** track, enter the desired CV into the ``CV Number`` field, the desired value into the ``CV Value`` field and press `Write CV`.  If Successful or unsuccessful, a message to that effect will appear in the log.

You can use the ``Common CVs`` drop list to select a CV. The appropriate value will be put into the `CV Number`` field on selection.

*Note: Programming on the Main (PoM) is not currently supported directly, though you can manually issue the appropriate commands from the throttle page.*

<div style="clear: both;"></div>

----

### WiFi configuration (EX-CSB1 or ESP32 ONLY. v5.7.0+ ONLY)

If you are using an **EX-CSB1**, ESP32 based EX-CommandStation and are are using the latest DEVEL versions of the  EX-CommandStation code (versions from 5.7.0), the ``config.h`` options for WiFi configuration are ignored by **EX-CSB1** or ESP32 **EX-CommandStation**.

Instead you can use the instructions on [this page](../../prepare-to-use/installer//config-wifi-esp32.md) to change the WiFi setting in **EX-WebThrottle**.

----

### Saving Startup or Serial Console Logs

When interacting with the **DCC-EX** team for support, you will likely be asked to provide the "startup logs", or output from the serial console of your device.

The bottom section of the throttle page of **EX-WebThrottle** is the console log.

Simple click the ``Copy`` button and paste the contents in the [Discord](/support/discord.md) or a text file to be sent to the developers.

==TODO== MEDIUM - This needs to be expanded.

----

## Locomotives

The **Locomotives** page allows you store a 'roster' of locomotives.  This is stored in the individual PC/computer, and cannot be accessed by any other computer, unless exported and imported into that computer.  The 'roster' cannot be accessed by any mobile device (phone app).

<span style="color:red">*Note: Use of this is not recommended as it may not be available in the new version of EX-WebThrottle when it is developed.*</span>

*Note: This is very different to the roster that can be stored in the **EX-CommandStation** itself*

----

## Function Maps

The **Function Maps** page allows you store collections of Function Maps.  This is stored in the individual PC/computer, and cannot be accessed by any other computer, unless exported and imported into that computer.  The 'functions maps' cannot be accessed by any mobile device (phone app).

<span style="color:red">*Note: Use of this is not recommended as it may not be available in the new version of EX-WebThrottle when it is developed.*</span>

*Note: This is very different to the functions stored with roster entries that can be stored in the **EX-CommandStation** itself.*

----

## Settings

The **Settings page** allows you to manage aspects of the **EX-CommandStation** apps.

* General
* Storage
* App

### General

* Theme
* Speed controller

![EX-WebThrottle - Settings - Speed Controller](../../_static/images//ex-webthrottle/settings-speed-controller.png){: align=right width=40% }

**Theme** Allows you change the appearance of the **EX-WebThrottle** screen to one of these options:

* Simple
* Metallic
* Dark

**Speed Controller** allows you to select one of these options:

* vertical
* Knob
* Circular

### Storage

<span style="color:red">*Note: Use of this is not recommended as it may not be available in the new version when it is developed.*</span>

* Export App data
* Import App data
* Wipe App data

## App

* Install as an App

==TODO== LOW - Install EX-Installer as an App
