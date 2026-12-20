## READ FIRST
- **README** of top directory : https://github.com/tmk/tmk_keyboard/blob/master/README.md
- **README** of target project(keyboard/converter) directory.

Note that you'll need to read **both**.


# Build
- [[FAQ/Build]]


# Keymap
- [[FAQ/Keymap]]
- [[FAQ/Keymap-Editor]]


# Flash
## Flash on Web
You can flash your device with AVR microcontroller directly in web browser at [Keymap Editor](#tmk-keymap-editor) or [here](https://www.tmk-kbd.com/AVRFlashOnWeb/).

Note that this support only AVR with Atmel proprietary bootloader. This is not for Arduino Leonardo and Pro Micro.
All TMK products should be supported.

### prerequisites
On Linux you need to install [udev rules](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#linux-udev-rules) file to get permission.

On Windows you need to install WinUSB driver refering to [this instruction](https://github.com/tmk/tmk_keyboard/wiki/WinUSB-Driver), or you can just use [Zadig](https://zadig.akeo.ie/) instead.

Tested on Chrome on ubuntu, Chrome and Edge on Windows 11.

### more info
https://github.com/tmk/AVRFlashOnWeb


## dfu-programmer
Install **dfu-programmer** with package manager like Brew, Mac Port, pacman, apt or anything. Or you can just download prebuilt binary file from [here](https://github.com/dfu-programmer/dfu-programmer/releases).

For Windows see [this](https://github.com/tmk/tmk_keyboard/wiki/dfu-programmer-for-Windows) also.

0. Boot your device into **Flash(Programming) mode** by **pressing button** on your device.
1. Execute commands below in terminal.
```
dfu-programmer <controller> erase --force
dfu-programmer <controller> flash <your_firmware.hex>
dfu-programmer <controller> launch
```
Third command is optional. Just replug to start up with new firmware.

- Remove `--force` and use `reset` instead of `launch` if you use older versions like **0.6.x**.

- Third command is optional. Just replug to start up your device with new firmware.

- `<controller>` part will be **atmega32u4**(for HHKB/FC660C/FC980C Alt Controllers and USB-USB Converter) or **atmega32u2**(for other Converters and Alps64). 

- `<your_firmware.hex>` part should be file path to firmware hex file. You can copy file path by draging the firmware file from Finder or Explorer into terminal window like [this](https://lifehacker.com/5382503/quickly-copy-file-paths-to-your-command-prompt-via-drag-and-drop).

### Permission
On Linux and Mac OSX you will need proper permission to operate your device and you can use [`sudo`](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#sudo) command for this purpose. On Linux you also can configure [udev rules](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#linux-udev-rules) to set permission. 



## avrdude
Newer versoins supports AVR DFU protocol.

https://manpages.debian.org/testing/avrdude/avrdude.1.en.html

You can use this command like below:

    $ avrdude -patmega32u2 -cflip1 -Uflash:w:example.hex

As of 2026-12 `flip1` support seems to be broken in ubuntu 26.04 package at least. You can still download avrdude from [official release](https://github.com/avrdudes/avrdude/releases).


## Atmel FLIP
This is official tool realeased by chip manufacturer and available for Linux and Windows. But this is old, try other tool first.

You can download from: https://www.microchip.com/developmenttools/ProductDetails/FLIP

Check [this](https://github.com/tmk/tmk_keyboard/wiki/FLIP) for usage.


## QMK Toolbox
This should work with TMK also. https://github.com/qmk/qmk_toolbox

You can download from: https://github.com/qmk/qmk_toolbox/releases



# Debug
## hid_listen
- https://github.com/tmk/hid_listen
- https://github.com/tmk/tmk_keyboard/wiki#hid_listen

Original hid_listen information and source code can be located at [PJRC page](https://www.pjrc.com/teensy/hid_listen.html).

## hid_listen can't recognize device
When debug console of your device is not ready you will see like this:

    Waiting for device:.........

once the device is pluged in then *hid_listen* finds it you will get this message:

    Waiting for new device:.........................
    Listening:

If you can't get this 'Listening:' message check below.

- Firmware should be built with `CONSOLE_ENABLE=yes` option in **Makefile**. TMK prebuilt firmwares are built with the option by default.

- You will need privilege to access the device. Use [`sudo`](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#sudo) on Mac and Linux like: 
`sudo hid_listen`



## xprintf()
You can use `xprintf()` to show values on debug console. You will need to include `print.h`.

```
#include "print.h"

xprintf("key: %02X\n", key);
```

Refer to this for format of `xprintf()` on AVR.

```
%[flag][width][size]type

flag
  A '0' means filled with '0' when output is shorter than width.
  ' ' is used in default. This is effective only numeral type.

width
  Minimum width in decimal number. This is effective only numeral type.
  Default width is zero.

size
  A 'l' means the argument is long(32bit). Default is short(16bit).
  This is effective only numeral type.

type
  'c' : Character, argument is the value
  's' : String placed on the RAM, argument is the pointer
  'S' : String placed on the ROM, argument is the pointer
  'd' : Signed decimal, argument is the value
  'u' : Unsigned decimal, argument is the value
  'X' : Hexdecimal, argument is the value
  'b' : Binary, argument is the value
  '%' : '%'
```

https://github.com/tmk/tmk_keyboard/blob/1a02ebcc612e9a9c0d87e02295c7258de3a70ccc/tmk_core/common/avr/xprintf.h#L64-L83



## Can't get message on console
Check the following:
- Make sure *hid_listen* finds your device. See [above](#hid_listen-cant-recognize-device).
- Enable debug by pressing **Magic**+d. See [Magic Commands](https://github.com/tmk/tmk_keyboard#magic-commands).
- Set `debug_enable=true`, usually in `matrix_init()` in **matrix.c** in your project directory.
- Disconnect other TMK devices with console function. See [Issue #97](https://github.com/tmk/tmk_keyboard/issues/97).
- Note that debug/print output **will not** appear in *hid_listen* during startup.


## Linux or UNIX like system requires Super User privilege
Just use 'sudo' to execute *hid_listen* with privilege.
```
$ sudo hid_listen
```

Or add an *udev rule* for TMK devices with placing a file in rules directory. The directory may vary on each system.

File: /etc/udev/rules.d/52-tmk-keyboard.rules(in case of Ubuntu)
```
# tmk keyboard products     https://github.com/tmk/tmk_keyboard
SUBSYSTEMS=="usb", ATTRS{idVendor}=="feed", MODE:="0666"
```

Also see [this](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#linux-udev-rules).



***

# Miscellaneous
## NKRO Doesn't work
First you have to compile firmware with this build option `NKRO_ENABLE` in **Makefile**.

Try `Magic` **N** command(`LShift+RShift+N` by default) when **NKRO** still doesn't work. You can use this command to toggle between **NKRO** and **6KRO** mode temporarily. In some situations **NKRO** doesn't work you need to switch to **6KRO** mode, in particular when you are in BIOS.

If your firmware built with `BOOTMAGIC_ENABLE` you need to turn its switch on by `BootMagic` **N** command(`Space+N` by default). This setting is stored in EEPROM and keeped over power cycles.

https://github.com/tmk/tmk_keyboard#boot-magic-configuration---virtual-dip-switch


## TrackPoint needs reset circuit(PS/2 mouse support)
Without reset circuit you will have inconsistent reuslt due to improper initialize of the hardware. See circuit schematic of TPM754.

- http://geekhack.org/index.php?topic=50176.msg1127447#msg1127447
- http://www.mikrocontroller.net/attachment/52583/tpm754.pdf


## Can't read column of matrix beyond 16 
Use `1UL<<16` instead of `1<<16` in `read_cols()` in **matrix.h** when your columns goes beyond 16.

In C `1` means one of **int** type which is **16bit** in case of AVR so you can't shift left more than 15. You will get unexpected zero when you say `1<<16`. You have to use **unsigned long** type with `1UL`.

* http://deskthority.net/workshop-f7/how-to-build-your-very-own-keyboard-firmware-t7177-270.html#p247051
* http://deskthority.net/workshop-f7/rebuilding-and-redesigning-a-classic-thinkpad-keyboard-t6181-60.html#p146279



## Pull-up Resistor
Keyboard converter needs pull up resistor on signal lines in most cases. Without the pull-up resistors it may not work correctly.

Place the resistor between VCC and signal line like diagram below. In general 1K Ohm is recommended for keyboard converters. You can use 1/10W or higher power rating of resistor.

See [this](https://github.com/tmk/tmk_keyboard/wiki/Pull%E2%80%90Up-Resistor
) for more details.


IBMPC converter(for example):
```
Keyboard                                       MCU(AVR)
   -----.                                      ,-----.
      5V|------------------------------+--+----|VCC  |
        |                              |  |    |     |
        |                              R  R    |     |
        |                              |  |    |     |
    DATA|------------------------------|--+----|PD0  |
   CLOCK|------------------------------+-------|PD1  |
        |                                      |     |
     GND|--------------------------------------|GND  |
   -----'                                      `-----'
R: 1K-4.7K Ohm resistor
```
Consult with instructions of target converter.




## Arduino Micro's pin naming is confusing
Note that Arduino Micro PCB marking is different from real AVR port name. D0 of Arduino Micro is not PD0, PD0 is D3. Check schematic yourself.
http://arduino.cc/en/uploads/Main/arduino-micro-schematic.pdf



## Bootloader jump doesn't work
Properly configure bootloader size in **Makefile**. With wrong section size bootloader won't probably start with **Magic command** and **Boot Magic**.
```
# Size of Bootloaders in bytes:
#   Atmel DFU loader(ATmega32U4)   4096    
#   Atmel DFU loader(AT90USB128)   8192    
#   LUFA bootloader(ATmega32U4)    4096             
#   Arduino Caterina(ATmega32U4)   4096             
#   USBaspLoader(ATmega***)        2048             
#   Teensy   halfKay(ATmega32U4)   512              
#   Teensy++ halfKay(AT90USB128)   2048
OPT_DEFS += -DBOOTLOADER_SIZE=4096
```
AVR Boot section size are defined by setting **BOOTSZ** fuse in fact. Consult with your MCU datasheet.
Note that **Word**(2 bytes) size and address are used in datasheet while TMK uses **Byte**.

AVR Boot section is located at end of Flash memory like the followings.
```
byte     Atmel/LUFA(ATMega32u4)          byte     Atmel(AT90SUB1286)
0x0000   +---------------+               0x00000  +---------------+
         |               |                        |               |
         |               |                        |               |
         |  Application  |                        |  Application  |
         |               |                        |               | 
         =               =                        =               =
         |               | 32KB-4KB               |               | 128KB-8KB
0x6000   +---------------+               0x1E000  +---------------+
         |  Bootloader   | 4KB                    |  Bootloader   | 8KB
0x7FFF   +---------------+               0x1FFFF  +---------------+

 
byte     Teensy(ATMega32u4)              byte     Teensy++(AT90SUB1286)
0x0000   +---------------+               0x00000  +---------------+
         |               |                        |               |
         |               |                        |               |
         |  Application  |                        |  Application  |
         |               |                        |               |
         =               =                        =               =
         |               | 32KB-512B              |               | 128KB-2KB
0x7E00   +---------------+               0x1FC00  +---------------+
         |  Bootloader   | 512B                   |  Bootloader   | 2KB
0x7FFF   +---------------+               0x1FFFF  +---------------+
```

And see this discussion for further reference.
https://github.com/tmk/tmk_keyboard/issues/179


## Special Extra key doesn't work(System, Audio control keys)
You need to define `EXTRAKEY_ENABLE` in **makefile** to use them in TMK.
```
EXTRAKEY_ENABLE = yes          # Audio control and System control
```
http://deskthority.net/workshop-f7/tmk-keyboard-firmware-collection-t4478-60.html#p157919


## Wakeup from sleep doesn't work
Basically you can get sleeping host wake by pressing any key.

In Windows check `Allow this device to wake the computer` setting in `Power Management` tab of **Device Manager**. Also check BIOS setting.


## Using Arduino?
**Note that Arduino pin naming is different from actual chip.** For example, Arduino pin `D0` is not `PD0`. Check circuit with its schematics yourself.

- http://arduino.cc/en/uploads/Main/arduino-leonardo-schematic_3b.pdf
- http://arduino.cc/en/uploads/Main/arduino-micro-schematic.pdf

Arduino leonardo and micro have **ATMega32U4** and can be used for TMK, though Arduino bootloader may be a problem.


## Using PF4-7 pins of USB AVR?
You need to set JTD bit of MCUCR yourself to use PF4-7 as GPIO. Those pins are configured to serve JTAG function by default. MCUs like ATMega*U* or AT90USB* are affeteced with this.

If you are using Teensy this isn't needed. Teensy is shipped with JTAGEN fuse bit unprogrammed to disable the function.

See this code.
```
    // JTAG disable for PORT F. write JTD bit twice within four cycles.
    MCUCR |= (1<<JTD);
    MCUCR |= (1<<JTD);
```
https://github.com/tmk/tmk_keyboard/blob/master/keyboard/hbkb/matrix.c#L67

And read **26.5.1 MCU Control Register – MCUCR** of ATMega32U4 datasheet.


## Adding LED indicators of Lock keys
You need your own LED indicators for CapsLock, ScrollLock and NumLock? See this post.

http://deskthority.net/workshop-f7/tmk-keyboard-firmware-collection-t4478-120.html#p191560

## Program Arduino Micro/Leonardo
Push reset button and then run command like this within 8 seconds.

```
avrdude -patmega32u4 -cavr109 -b57600 -Uflash:w:adb_usb.hex -P/dev/ttyACM0
```

Device name will vary depending on your system.

http://arduino.cc/en/Main/ArduinoBoardMicro
https://geekhack.org/index.php?topic=14290.msg1563867#msg1563867


## USB 3 compatibility
I heard some people have a problem with USB 3 ports, try a USB 2 port or attach via a USB 2 hub.


## Mac compatibility
### OS X 10.11 and Hub
https://geekhack.org/index.php?topic=14290.msg1884034#msg1884034


## Problem on BIOS(UEFI)/Resume(Sleep&Wake)/Power cycles
Some people reported their keyboard stops working on BIOS and/or after resume(power cycles).

As of now root of its cause is not clear but some build options seem to be related. In Makefile try to disable those options like `CONSOLE_ENABLE`, `NKRO_ENABLE`, `SLEEP_LED_ENABLE` and/or others. 

https://github.com/tmk/tmk_keyboard/issues/266
https://geekhack.org/index.php?topic=41989.msg1967778#msg1967778

## Desn't work with BIOS/EFI
Turn NKRO off by one of methods below.
1. Press Magic(LShift + RShift by default) + `n`
2. Build firmware with disabling NKRO in Makefile and flash it.

NKRO keyboard tends to work with some BIOS/EFI while not with others. 6KRO is likely to always work with most BIOS/EFI.

## FLIP doesn't work
### AtLibUsbDfu.dll not found
Remove current driver and reinstall one FLIP provides from DeviceManager.
http://imgur.com/a/bnwzy

## How to add extra button on PS/2 converter
> Sorry if this was asked already, could you describe the steps needed to add two extra buttons to the ps2_usb tmk converter? Or is there some support already? 
> I mean, buttons connected directly to some pins of the atmega32u4. 
> Thanks!

https://geekhack.org/index.php?topic=72052.msg2630974#msg2630974

You can add your code in `matrix_scan()` function to scan the buttons.
https://github.com/tmk/tmk_keyboard/blob/master/converter/ps2_usb/matrix.c#L144

The function is called repeatedly every so often in main loop and would be good place to add your code in this case. TMK converters translate scancode got from keyboard into key stataus as a bit in array `matrix[]`.

I think you can add state of those buttons into the array `matrix[]` using scancodes unused in your keyboard, for example F13(0x08) and F14(0x10). Use 'matrix_make()` and `matrix_break()` to change status of the button, like `matrix_make(0x08)` when it is pressed.
https://github.com/tmk/tmk_keyboard/blob/master/converter/ps2_usb/matrix.c#L407-L423

### Code by Laser
https://geekhack.org/index.php?topic=14618.msg2632125#msg2632125