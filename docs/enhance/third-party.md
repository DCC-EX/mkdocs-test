# Connecting to Third Party Apps

Some third party apps and devices, that are not just throttle apps, can connect and use an **EX-CommandStation**.

Below is a list of some of these and where you can get information on how to connect them to your **EX-CommandStation**.

!!! WARNING "We cannot provide support for them"

    In general, as these apps are not written or managed by the **DCC-EX** team, we may not be able to provide any support for them.
    
    We also cannot guarantee that they will continue to function with the **EX-CommandStation** in the long term.

<!-- ==TODO== LOW - Add other products -->

----

## JMRI

- [JMRI DCC-EX Page](https://www.jmri.org/help/en/html/hardware/dcc-ex/index.shtml)

## iTrain

- [iTrain](https://berros.eu/en/itrain/index.php)

## IoTT

- [IoTT](https://www.youtube.com/c/IoTTCloud)
- [South Downs Railway IoTT Channel](https://nicklebyhouse.co.uk/index.php/dcc-control/iott-channel)

## RocRail

- [RocRail  Wiki](https://www.rocrail-wiki.net/doku.php?id=dccpp:dccpp-en)

Note: It is unclear in their documentation, but:

- For an Arduino Mega based **EX-CommandStation**, ``CTS`` generally, but not always, should be *disabled*
- For an ESP32 or **EX-CSB1** based **EX-CommandStation**, ``CTS`` should be *disabled* and both ``DTR`` and ``RTS`` should be set to ``high``
- After making these changes, it is important to reboot your PC.
