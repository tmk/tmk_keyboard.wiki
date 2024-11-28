# Signal Capture Firmware

**WORK_IN_PROGRESS**

This is not that useful if you have already logic analyzer or oscilloscope.
This can be used by users who don't have such equipments to see signal of their keyboard.

'Signal Capture' firmwares code is available for converters listed below.

- IBMPC converter: https://github.com/tmk/tmk_keyboard/tree/signal_capture/converter/ibmpc_usb

- PC98 converter: https://github.com/tmk/tmk_keyboard/tree/signal_capture/converter/pc98_usb

## Prebuilt firmware
Download proper firmware `*_capture_*.hex` for your converter.

- https://github.com/tmk/tmk_keyboard/tree/signal_capture/converter/ibmpc_usb/binary
- https://github.com/tmk/tmk_keyboard/tree/signal_capture/converter/pc98_usb/binary

## Build firmware
Build 'Signal Capture' firmware and flash it onto your converter with commands like below.

    make -f Makefile.capture clean
    make -f Makefile.capture
    make -f Makefile.capture dfu


## Capture record
Signal Capture prints signal data in text format on [`hid_listen`](https://github.com/tmk/tmk_keyboard/wiki#hid_listen) like below.
```
0021 0001 0001 6401 D423 D5C2 D720 D962 DBD0 DE22 DF53 E091 E2E3 E402 
```

### Convert into VCD format
Capture records need to be convertered into [Value Change Dump(VCD)](https://en.wikipedia.org/wiki/Value_change_dump) format using [tmk_core/common/capture2vcd.py](https://github.com/tmk/tmk_keyboard/blob/signal_capture/tmk_core/common/capture2vcd.py) to see signal.

You need to install [pyvcd](https://github.com/westerndigitalcorporation/pyvcd) before using the script.

    $ pip3 install pyvcd

To convert into VCD format:

    $ python3 capture2vcd.py <capture_file>

or

    $ cat <capture_data> | python3 capture2vcd.py


### View signals
You can see converted VCD data with tool like [Sigrok PulsView](https://sigrok.org/wiki/Downloads).


![](https://i.imgur.com/om5h8ez.png)



## Internals
### Capture record format
Captured data are stored in ring buffer at AVR SRAM(0x100-2FF) temporarily and then, printed in format below.

```
# Capture record format:
#
#   P: pin state(4-bit)
#   TTT: timer[us](0-4095)
#   CC: timer overflow count(1-255)
#
#   1. Pin change:      TTTP
#   pin state should be changed from state of previous record.
#   TTT indicates time(12-bit):     0-FFFh(4095)
#
#   2. Timer overflow count:    CC0P
#   pin state should be same as state of previous record.
#   CC indicates time elapsed:      CC(1-255) * 1000h(4096)
#
#   3. Timer overflow count rollover:    000P
#   pin state should be same as state of previous record.
#   this indicates time elapsed:    256 * 1000h(4096), around 1sec
```

# Sigrok
- https://sigrok.org/wiki/Main_Page
- https://sigrok.org/wiki/Downloads

## PulseView
- https://sigrok.org/wiki/PulseView

## Decoder
- https://sigrok.org/wiki/Protocol_decoder_API
- https://sigrok.org/wiki/Protocol_decoder_HOWTO

### Installation
Just place decoder holder in `~/.local/share/libsigrokdecode/decoders` on Linux and macOS, or 
`%ProgramData%\libsigrokdecode\decoders` on Windows.

### IBMPC AT/XT
- https://github.com/tmk/decoder-ibmpc_atxt
- https://github.com/tmk/decoder-ibmpc_kbd

![](https://user-images.githubusercontent.com/424590/169610559-9e1c3042-5500-4f4f-b546-53718c959a38.png)

### ADB
- https://github.com/tmk/decoder-adb

![](https://user-images.githubusercontent.com/424590/169636730-023f5f22-813d-4fe3-977e-885af3a91444.png)