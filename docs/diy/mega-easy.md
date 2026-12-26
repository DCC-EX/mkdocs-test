# Easy build - Arduino Mega + EX-MotorShield8874

!!! note ""
    The instructions on this page are the steps required to use an **EX-MotorShield8874** motor shield to build an **EX-CommandStation**. To use the Standard Arduino Motor Shield, or other supported motor driver, refer to the [harder build page](mega-harder.md).

**DO NOT USE ANY OTHER SHIELD TYPE WITHOUT FIRST CHECKING OUR DETAILED INSTRUCTIONS FOR THAT SHIELD.**

!!! note "Versions from 5.9 cannot be installed"

     **EX-CommandStation** from version 5.9 cannot be installed on an Arduino Mega.  
     Version 5.6.x are the last version that will work reliably on the Arduino Mega.  Those versions will continue to be supported and receive bug fixes as needed, but the Arduino Mega will not receive any new features.

## What you need

To build a basic DIY **EX-CommandStation** with an **EX-MotorShield8874** in easy steps you will need:

- A PC or laptop (Not a Raspberry Pi) running a reasonably recent versions of Windows, Linux or macOS
- An Arduino Mega microcontroller or Elegoo clone.
- USB cable to connect your PC to the microcontroller.
- an [EX-MotorShield8874](/products/ex-motorshield8874/ex-motorshield8874.md) to power the track.
- A double-insulated DC [power supply](/diy/power.md) with a voltage suitable for your layout/locos.
- (Optional) [EX-WiFiShield8266](/products/ex-wifishield8266/ex-wifishield8266.md) to use Wi-Fi throttles.

## Step-by-Step Build

### 1. Prepare your Arduino Mega

1. Use sticky tape or similar to cover up the barrel connector on the Mega. (Power to the microcontroller will be provided by the **EX-MotorShield8874** shield and you don't want accidents.)

2. If you have an older Arduino Mega with the large USB-B type connector, use kapton tape, electrical tape, sticky tape or similar to cover the top of the USB connector on the mega. This prevents any accidental contact with the underside of the motor shield.

    ![connectors](../_static/images/mega/mega1.png){ width=400px }

    *Not required for later Megas that came wth MicroUSB or USB-C connectors.*

3. Mount your Mega on a 3D printed tray, a piece of plastic card or wood to make sure that the underside solder points are insulated.

    This prevents damage to the boards from an electrical short, if you accidentally place your **EX-CommandStation** down on a tool, coin or even your track.

### 2. Mount the EX-MotorShield8874

**DO NOT USE ANY OTHER SHIELD TYPE WITHOUT FIRST CHECKING OUR DETAILED INSTRUCTIONS FOR THAT SHIELD.**

1. Make sure the pins are straight.
2. Line up the shield with the connectors at the same end as the mega and carefully insert the pins. This is easiest if you insert one side slightly first. Don't force anything, there will be a visible gap  between the bottom of the motor board and the top of the headers.

Check your work. Look under and through where the boards connect, make sure no pins missed the holes and got bent so that they run along the outside of the headers.

![Mounted EX-8874](../_static/images/mega/mega2.png){ width=400px }  
![Mounted EX-8874](../_static/images/mega/mega3.png){ width=400px }

### 3. Optionally Install WiFiShield - ***OPTIONAL***

1. Prepare your **EX-WiFiShield8266** by removing the two jumpers, see picture.  
![WiFi Jumpers](../_static/images/mega/mega4.png){ width=400px }
2. Mount the Wi-Fi shield on the **EX-8874** noting the correct orientation in the pictures and there will be 2 pins on either side which are deliberately missing.  
![WiFi shield](../_static/images/mega/mega5.png){ width=400px }
3. Use a male-female Dupont wire (normally supplied with the shield) to connect to any one of the row of Tx pins on the Wi-Fi Board, and connect the other end to the Rx1 pin on the mega (pin 19). See photo below.
4. Take a second jumper wire and connect it to any one of the row of Rx pins on the Wi-Fi Board and connect the other end to Tx1 on the mega (pin 18).  
![txrx](../_static/images/mega/mega6.png){ width=400px }
5. Use a small piece of sticky tape or similar to keep the Dupont wires firmly in place in the mega header sockets. They are easily knocked out.

### 4. Connect your power supply

We recommend you label the power supply so that it does not get confused with others of different voltages you may use later. Plug in to the barrel connector on the **EX-MotorShield8874** shield (NOT the Mega).

### 5. Connect to your PC

Using a suitable USB cable (must carry both Data and Power, not all cables do this!) connect the Mega USB to your PC.

### 6. Connect your track

The **EX-MotorShield8874** track connectors unplug for easy access.
    If you only have one piece of track for testing, wire it to the PROG track plug.

 1. Your PROG track is wired to the green socket closest to the power barrel connector.
 2. The MAIN track is wired to the far connector.

![CONNECTIONS](../_static/images/mega/mega7.png){ width=400px }

### 7. Load the software

Congratulations, you have built a DIY **EX-CommandStation** the easy way. But you now must load the software to be able to use it.

For simplicity, software loading is best done with the [EX-Installer](installer.md)
