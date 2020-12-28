Besides **real joysticks**, that you can plug in MEGA65's joystick ports, ZX-Uno @ MEGA65 also supports an **emulated joystick**: Switch on <kbd>CAPS LOCK</kbd> on your MEGA65 keyboard. Now you can use the cursor keys <kbd>&#8592;</kbd> <kbd>&#8594;</kbd> <kbd>&#8593;</kbd> <kbd>&#8595;</kbd> as joystick and the <kbd>Space</kbd> bar as fire button.

When you power on the machine, all three joystick ports, i.e. the two real joystick ports #1 and #2 as well as the emulated joystick port are all configured to act as "Sinclair P2 ("right" joystick port)". If you are playing alone (only one joystick needed), then you just need to configure your game to use "Sinclair" - or sometimes it is also called "Interface 2" - as Joystick and everything will just work.



currently supports two types of joysticks: **Real joysticks**

* **Real joystick**: If you want to play with only one joystick, then it does not matter, if you plug it into port #1 or port #2. If you want to

* **Emulated joystick**: 

There were several competing [Joystick Standards](http://www.retroisle.com/general/spectrum_joysticks.php) for the ZX Spectrum. We are supporting:

* Kempston
* Sinclair P1 ("left" joystick port)
* Sinclair P2 ("right" joystick port)
* Cursor
* Fuller

#### Joystick TODOs

* Currently, you need to directly write to ZX UNO registers to configure the joysticks.
  We might want to make this configurable: Which joystick is emulated when CAPS LOCK is on?
  (Also explain this in the keyboard mapping Wiki.)
  Which joystick is being emulated when a hardware joystick in port #1 is used? 
* Describe the debouncing (5ms for the axis, 1ms for the button); add a Register for making it configurable?
