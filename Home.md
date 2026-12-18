Welcome to the tmk_keyboard wiki!

# TMK Products
You can buy here to support this project.

[TMK Keyboard Service @ Geekhack.org](https://geekhack.org/index.php?board=198.0)

- [HHKB Alt Controllers](https://geekhack.org/index.php?topic=71517.0)
- [Converters](https://geekhack.org/index.php?topic=72052.0)(USB-USB, PS/2, ADB, NeXT, M0110, IBM4704, SUN, X68K...)
- [Alps64 PCB](https://geekhack.org/index.php?topic=69740.0)(60% keyboard for Alps SKCM/SKCL)
- [FC660C Alt Controller](https://geekhack.org/index.php?topic=90317.0)
- [FC980C Alt Controller](https://geekhack.org/index.php?topic=91842.0)



# Keymap
- [[Keymap]] - internal details
- [[FAQ Keymap]]
- [[Keymap examples]] - share ideas
- [[Keymap: Custom Key Action]]
- [[Keycode]]

## TMK Keymap Editor
Keymap editor is available for TMK products. You can edit keymap and download firmware with web browser, you don't have to build firmware from source code.
- [TMK Keymap Editor online](http://www.tmk-kbd.com/tmk_keyboard/editor/)
- [[TMK Keymap Editor Usage|Keymap Editor]]
- [[TMK Keymap Editor FAQ|FAQ Keymap Editor]]

You can flash firmware direclty in web browser using [Flash on Web](#flash-on-web) feature.


# Build firmware
Use `git clone` to get codes in this repo. 'Download ZIP' link [**won't work**](https://github.com/tmk/tmk_keyboard/issues/742) because you need to `git submodule` to get libraries.

    $ git clone https://github.com/tmk/tmk_keyboard.git
    $ cd tmk_keyboard
    $ git submodule init
    $ git submodule update

Move to project directory.

    $ {keyboard, converter}/<project_name>

Build with proper makefile such as `Makefile.unimap`.

    $ make clean -f Makefile.unimap
    $ make all   -f Makefile.unimap

You will see firmware HEX file in current directory, for example `<project_name>_unimap.hex`.

## Build with custom keymap
To build with your custom keymap file you need to add `KEYMAP=<keymap_name>` to the commands.
`<keymap_name>` is `hasu` if your kemap file is `unimap_hasu.c`, for example.

    $ make clean -f Makefile.unimap KEYMAP=<keymap_name>
    $ make all   -f Makefile.unimap KEYMAP=<keymap_name> 


## Build environment
### AVR GCC
Cofirmed that AVR GCC 5.4.0(ubuntu) and 7.3.0(Microchip/Atmel) works.

Use [toolchain provided by Microchip/Atmel](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers) if you have problem with newer versions of GCC.

- With GCC 8 and newer ibmpc_usb converter has firmware size issue. [#741](https://github.com/tmk/tmk_keyboard/issues/741)

GCC Release Notes: https://gcc.gnu.org/releases.html


### Build on Windows
Don't use WinAVR with TMK anymore unless you know what you are doing and can help yourself. Instead use one of methods below.

- [[Build on VirtualBox]] (recommended)
- [[Build on Ubuntu On Windows10]]
- [Atmel AVR toolchain + Cygwin/MinGW](https://github.com/tmk/tmk_keyboard/blob/master/tmk_core/doc/build.md#1-install-tools)


### Build on Mac
You can setup tools for AVR with [Homebrew](http://brew.sh/) by following commands. And refer to [build doc](https://github.com/tmk/tmk_keyboard/blob/master/tmk_core/doc/build.md#build-firmware).


```
brew tap osx-cross/avr
brew install avr-gcc
brew install dfu-programmer
```

[MacPorts](https://www.macports.org/), [CrossPack](https://obdev.at/products/crosspack/index.html) or [[Build on VirtualBox]] may be option if you want.


### Build on Linux
If you are on Ubuntu or similar distribution you will need to install following packages.

    git unzip build-essential make

for AVR microcntroller:

    gcc-avr avr-libc binutils-avr dfu-programmer

for ARM Cortex-M:

    binutils-arm-none-eabi gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib dfu-util



# Flash firmware


If you are using TMK keymap editor you can use **Flash on Web**. This would be effortless in most cases.

If you are familiar with command line interface **dfu-programmer** is recommended. Newer version of **avrdude** can be used also.

If you prefer graphical inteface you can try **QMK Toolbox** or **Atmel FLIP**.

To flash firmware you can use one of following methods:

- Flash on Web
- dfu-programmer
- avrdude
- QMK Toolbox
- Atmel FLIP

## Flash on Web


You can flash your device with AVR microcontroller directly in web browser at [Keymap Editor](#tmk-keymap-editor) or [here](https://www.tmk-kbd.com/AVRFlashOnWeb/).

1. Turn into flash/programming mode by pressing button on your device.
2. Click 'Flash on Web' button. This brings up device list dialog. 
3. Select your device in the dialog. It is listed like '**ATm32U4DFU**' or '**ATmega32U2 DFU**'.

This freature is supported on Chromium-based browsers like **Google Chrome**, **Brave** or **Microsoft Edge**, not on **Firefox** and **Safari** unfortunately.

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

0. Boot your device into **Flash(Programming) mode** before flashing. Usually you can start the mode by **pressing button** on the device.

1. To flash firmware run three commands in terminal(cmd.exe for Windows/Terminal.app for Mac).
```
dfu-programmer <controller> erase --force
dfu-programmer <controller> flash <your_firmware.hex>
dfu-programmer <controller> launch
```
- Remove `--force` and use `reset` instead of `launch` if you use older versions like **0.6.x**.

- Third command is optional. Just replug to start up your device with new firmware.

- `<controller>` part will be **atmega32u4**(for HHKB/FC660C/FC980C Alt Controllers and USB-USB Converter) or **atmega32u2**(for other Converters and Alps64). 

- `<your_firmware.hex>` part should be file path to firmware hex file. You can copy file path by draging the firmware file from Finder or Explorer into terminal window like [this](https://lifehacker.com/5382503/quickly-copy-file-paths-to-your-command-prompt-via-drag-and-drop).

### Permission
On Linux and Mac OSX you will need proper permission to operate your device and you can use [`sudo`](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#cant-program-on-linux-and-mac) command for this purpose. On Linux you also can configure [udev rules](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#linux-udev-rules) to set permission. 


## avrdude
Newer versoins supports AVR DFU protocol.

https://manpages.debian.org/testing/avrdude/avrdude.1.en.html

You can use this command like below:

    $ avrdude -patmega32u2 -cflip1 -Uflash:w:example.hex

As of 2026-12 `flip1` support seems to be broken in ubuntu 26.04 package at least. You can still download avrdude from [official release](https://github.com/avrdudes/avrdude/releases).


## QMK Toolbox
This probably works for TMK also. https://github.com/qmk/qmk_toolbox

You can download from: https://github.com/qmk/qmk_toolbox/releases


## Atmel FLIP
This is official tool realeased by chip manufacturer and available for Linux and Windows.

You can download from: https://www.microchip.com/developmenttools/ProductDetails/FLIP

Check [this](https://github.com/tmk/tmk_keyboard/wiki/FLIP) for usage.





# Debug
## Debug Console
Refer to [[FAQ#debug-console]] also.

### hid_listen
Use [hid_listen](https://github.com/tmk/hid_listen) command line tool to see debug outputs. Run `hid_listen` from command line interface such as [Terminal.app](https://en.wikipedia.org/wiki/Terminal_(macOS)) or [Command Prompt](https://en.wikipedia.org/wiki/Cmd.exe).

Download:
- Linux: [hid_listen.linux](https://github.com/tmk/hid_listen/raw/master/binaries/hid_listen.linux)
- Mac: [hid_listen.mac64](https://github.com/tmk/hid_listen/raw/master/binaries/hid_listen.mac64)
- Windwos: [hid_listen.exe](https://github.com/tmk/hid_listen/raw/master/binaries/hid_listen.exe)


For Mac users, you will need run commands below in Terminal once after download `hid_listen.mac64`.
```
$ chmod +x hid_listen.mac64
$ xattr -c hid_listen.mac64
```

Note: You can't use QMK Toolbox for serious debug. It misses debug outputs for some reason as of 2021-09.
**Use hid_listen directly from cmd.exe, PowerShell or Terminal.**


### xprintf()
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


## Magic commands for debug
`Magic` keybind is `LShift + RShift` on many keyboards and `Power` key on ADB converter by default.
But `Magic` keybind can be vary on each project, check `config.h` in project directory.

- `Magic + H`
Help

- `Magic + V`
Version and build options

- `Magic + D`
General debug print

- `Magic + K`
Keyboard report

- `Magic + X`
Matrix state

To change magic keybind you have to change it in `config.h` and build firmware. You can't change in Keymap Editor.
```
#define IS_COMMAND() ( \
    keyboard_report->mods == (MOD_BIT(KC_LSHIFT) | MOD_BIT(KC_RSHIFT)) || \
    keyboard_report->mods == (MOD_BIT(KC_LALT) | MOD_BIT(KC_RALT)) \
)
```