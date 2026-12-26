# Release Checklist

Everything on this page supports the team being able to determine when these docs can be released.

This is a list of to do items that will allow us to release this new documentation, and move the existing to a separate 'legacy-docs' URL for reference only.

## Content

- Conductor friendly getting started with RTR and officially supported Mega DIY stack only:

    - [x] General getting started page
    - [x] General EX-CommandStation page
    - [x] Clarity on what you need including **good and recommended** power supplies
    - [x] **EXRAIL** under EX-CS
    - [x] TrackManager under EX-CS - no waveform/DC PWM details, they can be a reference later, just focus on config and use
    - [ ] **EX-CSB1** RTR information - must be complete
    - [x] Mega DIY stack page - Mega + EX8874/Arduino R3 + WiFiShield8266 only (no hardware mods, plug n play only)

- Advanced DIY stacks:

    - [x] ESP32
    - [x] Nucleo

- Product pages for:

    - [ ] CommandStation (includes **EXRAIL**, TrackManager and Nodes)
    - [x] **EX-CSB1**
    - [x] **EX-Motorshield8874**
    - [x] **EX-WiFiShield8266**
    - [x] **EX-Toolbox**
    - [x] **EX-WebThrottle**
    - [ ] **EX-IOExpander**
    - [x] **EX-Turntable**


- Better how to get help and support info:

    - [x] How to use Discord, code snippets, upload files, raise a ticket
    - [ ] What are the logs/file required, how to get them

- EX-CommandStation troubleshooting steps:

    - [ ] USB issues - drivers, cables, ports, permissions, other programs open
    - [ ] WiFi/serial interfering
    - [ ] WiFi issues
    - [ ] **EX-Installer** common issues
    - [ ] Not seeing roster/routes/turnouts in throttles/JMRI

- I2C more accessible information:

    - [ ] As close to "out-of-the-box" as we can get device list (Adafruit, Qwiic, etc.)
    - [ ] Wiring/pullups/distance in layman's terms
    - [ ] Default device addresses and how to disable
    - [ ] Troubleshooting steps

- Purchasing information for hardware:

    - [x] Official **DCC-EX** reseller stores
    - [x] Recommended third-party suppliers

- [x] **EXRAIL** command reference from doxyGen
- User journeys to guide users through the site:

    - [x] Brand new users no knowledge
    - [x] Just want to run trains
    - [ ] Just want to run trains - DC only version
    - [ ] Wanting to add accessories
    - [x] Wanting to animate/automate
    - [ ] Large club layout
    - [ ] Downloader

- [x] Add donation info

## Release QA Items

- [ ] Proof-reading all pages but not by original author
- [ ] Address all ==TODO== markers [search for ==TODO==](?TODO) or view the [To-Do/Task List page](/contributing/todo-report.md)

## Menu and Page Structure

- [ ] All hardware pages should "next" onto the **EX-Installer** **EX-CommandStation** configuration instructions, maybe nav plugin extension, maybe JS
- If DIY on tap nav menu, RTR must be their too, choose:

    - [x] Both DIY and RTR on nav menu
    - [ ] ~~Move both under products menu~~

- Redirects for key items from the previous site, and QR codes on hardware devices

    - [x] **EX-CSB1** QR code
    - [x] **EX-8874** QR code
    - [x] show QR codes for Toolbox, and ED.
    - [ ] and any other recommended throttle apps.

- [ ] ~~Page numbers should be double digits (leading 0)~~

## Styling

- [ ] Revisit navigation menu bar colouring
- [x] Table separator colours are almost invisible
- [ ] Validate all colours are accessible friendly (reports links might be difficult to read)

## Team Info

- [x] Ensure ProperDocs contributor guide covers all customisations

    - [x] How to use our logos
    - [x] Grid cards
    - [x] CSS/JS customisations
    - [x] Custom plugins
    - [x] Custom footer
    - [x] How we use Material extensions
    - [x] Icons/emojis
    - [x] Snippets

- [x] About Us page

## Release To Do

- [x] GitHub workflow to build these docs on push/merge
- [ ] ~~GitHub workflow must use strict mode to error on all warnings and errors~~ This causes too many problems
- [ ] News article on existing site ahead of release
- [ ] News article with this release

-----

## General TODOs

- ==TODO== LOW - Need to change the 'WiThrottle' iOS app references to 'ThrottleCard'
