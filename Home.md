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
On Linux and Mac OSX you will need proper permission to operate your device and you can use [`sudo`](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#sudo) command for this purpose. On Linux you also can configure [udev rules](https://github.com/tmk/tmk_keyboard/wiki/FAQ-Build#linux-udev-rules) to set permission. 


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


# Build
How to [Build firmware](https://github.com/tmk/tmk_keyboard/wiki/Build)


# Debug
Refer to [[FAQ#debug]] also.

## hid_listen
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

# Troubleshooting
[[Troubleshooting]]

First use the latest version of prebuilt firmware with default configuration to test. Prebuilt firmware can be found in Keymap Editor or located at `binary` directory in github repo.