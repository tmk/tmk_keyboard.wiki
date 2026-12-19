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





# Build Options
```
BOOTMAGIC_ENABLE ?= no  # Virtual DIP switch configuration(+1150)
MOUSEKEY_ENABLE ?= yes  # Mouse keys(+2200)                                                                            
EXTRAKEY_ENABLE ?= yes  # Audio control and System control(+400)
CONSOLE_ENABLE ?= yes   # Console for debug(+4150)
COMMAND_ENABLE ?= no    # Commands for debug and configuration(+3600)
NKRO_ENABLE ?= yes      # USB Nkey Rollover(+350)

KEYMAP_SECTION_ENABLE ?= yes
UNIMAP_ENABLE ?= yes

# IBMPC Options
IBMPC_SECONDARY ?= yes          # enable secondary interface(+800)
IBMPC_MOUSE_ENABLE ?= yes       # enable mouse support(+2000)


NO_KEYBOARD ?= no               # disable keyboard function. LUFA only atm
```

## Build Configs
### NO_KEYBOARD
### NKRO_6KRO_ENABLE
### TMK_LUFA_DEBUG
### MOUSE_EXT_REPORT
Mouse Extended Report support

## Preprocessor Macro


Mechanical Locking support
--------------------------
This feature makes it possible for you to use mechanical locking switch for `CapsLock`, `NumLock`
or `ScrollLock`. To enable this feature define these macros in `config.h` and use `KC_LCAP`, `KC_LN
UM` or `KC_LSCR` in keymap for locking key instead of normal `KC_CAPS`, `KC_NLCK` or `KC_SLCK`. Res
ync option tries to keep switch state consistent with keyboard LED state.

    #define LOCKING_SUPPORT_ENABLE
    #define LOCKING_RESYNC_ENABLE
