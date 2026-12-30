# TSAL UPS Board

The TSAL UPS board powers the TSAL from the LVS, and from its own backup battery when the LVS is switched off.

## Features

* **Automatic Switchover** Between the LVS and the Backup Battery
* **13.5 V Battery Charger** That Runs From the LVS
* **Battery Undervoltage Cut-Off**
* **Illuminated ESO Button** to Switch Off the Battery Supply
* **Reset Pulse to the TSAL Logic** When the LVS Is Switched On
* **Status LEDs** for Charging, Charged, Main and Backup Supply

![Render Preview](docs/render.jpg)

## Cloning

A recursive clone must be used to download the `kicad-library` repository:

    git clone --recursive https://github.com/york-fs/tsal-ups.git
