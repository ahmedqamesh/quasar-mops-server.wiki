## About mobshub
**MoPSHub** should manage a large number 32 individual CAN buses to the MOPS chips Task:
1. Control the readout of the MOPS chips.
2. Aggregate measurements from the MOPS chips.
3. Send out all measurements to DCS control station.

## Getting started
**Hardware setup**<br/>
* Readout hardware: General information about the different hardware platforms and their setup.
* Readout hardware configuration: How to use the IP address, JTAG, flash memory etc
* Additional hardware: Single Chip/ Needle Probe Card, Displayport-to-SMA adapter card etc.

**Firmware**<br/>
* [Firmware download](https://gitlab.cern.ch/Wuppertal/mopshub) of stable releases.
* Development versions can be used to test new features before they are implemented in the next stable release.
* Firmware manager can be used to compile and flash firmware in a convenient shell environment.

**Installation**<br/>
* [Install side Packages and libraries](https://github.com/ahmedqamesh/quasar-mops-server/wiki/Install-side-Packages-and-libraries)for Quasar OPCUA
**Special topics**<br/>
* [Important commands](https://github.com/ahmedqamesh/quasar-mops-server/wiki/Important-commands) to display info about the device itself