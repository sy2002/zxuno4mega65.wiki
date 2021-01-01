1. [Prepare](#1-prepare-an-sd-card) an SD card<br><br>
   Insert the SD card into the **internal** SD card slot of the MEGA65 (the one in the bottom tray):
   This is currently the only SD card slot, that we support.

2. [Choose](#2-choose-the-right-core-and-install-it) the right core and [install](#1-choose-the-right-core-and-install-it) the ZX-Uno @ MEGA65 Core on your machine.

4. Run a bunch of tests to check if everything works

5. Learn more about the [[Keyboard Mapping]]

6. Learn more about how to use [[Joysticks]]

## 1. Prepare an SD Card

You can use your existing MEGA65 SD card and just add the folders and files mentioned here; you do not need to use a new card.
If you decide to use a new card, then make sure that it is a SDHC card between 4 GB and 32 GB formatted as FAT32.

Only the first two following steps (1) and (2) are mandatory. In the other steps, some helpful tests and games are copied to the
SD card, so that you can check the basic and advanced functionality of the core: Graphics inkl. ULAplus, sound, keyboard, joystick.
Additionally we will deliberately download some 48k games that need a manual switch to 48k mode, so that you can test that, too.

1. ZX-Uno @ MEGA65 needs **ESXDOS** (http://esxdos.org) to access the SD card.<br>
   We are currently supporting version 0.8.8, download it [here](http://www.esxdos.org/files/esxdos088.zip).

2. From the unzipped ESXDOS archive, copy the folders `BIN`, `SYS` and `TMP` to your SD Card.
   You do not need the other files outside these three subfolders.

3. Create a new folder called `zx` and inside this folder create three more folders: `demos`, `games` and `tests`.

4. Download the keyboard and joystick test program [testkeys.tap](https://github.com/sy2002/zxuno4mega65/raw/master/test/keyb_test/testkeys.tap)
   and copy it into the `tests` folder.

5. Copy the following downloads into the `games` folder. You might want to rename them to the 8.3 naming scheme for
   a more convenient file name display in ESXDOS:
  
   a) [Rick Dangerous](http://abrimaal.pro-e.pl/zx/rick-dangerous.tap.zip), ULAPplus version, runs directly from NMI menu<br>
   b) [Commando](http://abrimaal.pro-e.pl/zx/commando.zip), ULAplus version, needs a manual switch to 48k mode<br>
   c) [Boulder Dash](https://www.worldofspectrum.org//pub/sinclair/games/b/BoulderDash.tap.zip), standard version, runs directly from NMI menu

6. Copy the following downloads into the `demos` folder. 

   a) [aeon by Triebkraft & 4th Dimension](ftp://ftp.untergrund.net/users/diver4d/tbk4d-08-aeonfinal.zip)<br>
   b) [mescaline synesthesia by deMarche](ftp://ftp.untergrund.net/users/diver4d/tum09/low-end%20demo/zx_demo_mescaline_synesthesia_with_emu.zip)<br>
   c) [recycler by Thesuper](https://files.scene.org/get/parties/2012/chaosconstructions12/zx_demo/recycler_by_thesuper.zip)

7. In general, when you copy software to your SD card: Make sure that you use the `.tap` format. Other formats will most probably not work.
   
## 2. Choose the right core and install it

At the time of writing this in January 2020, there are two MEGA65 models out there in the wild: **R2** and **R3** (aka DevKit).
Pick your model in the table below. Download the `.cor` file, if you'd like to install it as described in the
[MEGA65 User's Guide](https://files.mega65.org/news/MEGA65-User-Guide.pdf)
*Chapter 5 Cores and Flashing*. Otherwise, you can also use MEGA65's `M65 Command Line Tool` as descibed in 
*Chapter 12 Data Transfer and Debugging Tools* or Vivado's `Hardware Manager` to directly upload the bitstream (`.bit`) using
an FPGA JTag connection.

| Your MEGA65                 | Model           | Core File&nbsp;&nbsp;`.cor` | Bitstream&nbsp;&nbsp;`.bit`
|:----------------------------|:----------------|:----------------------------|:------------------
| [[/assets/mega65-r2.jpg]]   | MEGA65&nbsp;R2  | [zxuno08.cor](https://github.com/sy2002/zxuno4mega65/raw/master/bin/R2/zxuno08.cor)| [zxuno08.bit](https://github.com/sy2002/zxuno4mega65/raw/master/bin/R2/zxuno08.bit)
| [[/assets/mega65-r3.jpg]]   | MEGA65&nbsp;R3  | Core                        | Bit

