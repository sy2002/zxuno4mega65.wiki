1. [Choose](#1-choose-the-right-core-and-install-it) the right core and [install](#1-choose-the-right-core-and-install-it) the ZX-Uno @ MEGA65 Core on your machine. Power-off your device afterwards.

2. [Prepare](#2-prepare-an-sd-card) an SD card

3. Insert the SD card into the slot for MEGA65's **internal** card (the one in the tray): This is currently
   the only SD card slot, that we currently support. Power-on your device and use <kbd>No Scroll</kbd> to boot the ZX-Uno @ MEGA65 Core.

4. Run a small test to check if the basics are working

5. Learn more about the [[Keyboard Mapping]]

6. Learn more about how to use [[Joysticks]]

## 1. Choose the right core and install it

At the time of writing this in January 2020, there are two MEGA65 models out there in the wild: **R2** and **R3** (aka DevKit).
Pick your model in the table below. Download the `.cor` file, if you'd like to install it as described in the
[MEGA65 User's Guide](https://files.mega65.org/news/MEGA65-User-Guide.pdf)
*Chapter 5 Cores and Flashing*. Otherwise, you can also use MEGA65's `M65 Command Line Tool` as descibed in 
*Chapter 12 Data Transfer and Debugging Tools* or Vivado's `Hardware Manager` to directly upload the bitstream (`.bit`) using
an FPGA JTag connection.

| Your MEGA65                 | Model           | Core File&nbsp;&nbsp;`.cor` | Bitstream&nbsp;&nbsp;`.bit`
|:----------------------------|:----------------|:----------------------------|:------------------
| [[/assets/mega65-r2.jpg]]   | MEGA65&nbsp;R2  | Core                        | Bit
| [[/assets/mega65-r3.jpg]]   | MEGA65&nbsp;R3  | Core                        | Bit

## 2. Prepare an SD Card

You can use your existing MEGA65 SD card and just add some files; you do not need to use a new card.
If you decide to use a new card, then make sure that it is a SDHC card between 4 GB and 32 GB formatted as FAT32.

1. ZX-Uno @ MEGA65 needs **ESXDOS** (http://esxdos.org) to access the SD card.<br>
   We are currently supporting version 0.8.8, download it [here](http://www.esxdos.org/files/esxdos088.zip).
2. From the unzipped ESXDOS archive, copy the folders `BIN`, `SYS` and `TMP` to your SD Card.
3. Y