## Resources
### Public documentation for Logitech - See its google drive
https://github.com/Logitech/cpg-docs
### HID++ 1.0
https://lekensteyn.nl/files/logitech/logitech_hidpp10_specification_for_Unifying_Receivers.pdf
### HID++ 2.0
https://lekensteyn.nl/files/logitech/logitech_hidpp_2.0_specification_draft_2012-06-04.pdf


### tool on Linux
- https://github.com/PixlOne/logiops


# Solaar
https://github.com/pwr-Solaar/Solaar
### Documents
https://pwr-solaar.github.io/Solaar/

```
$ solaar --version
solaar 1.1.11+dfsg-2

$ solaar show
solaar version 1.1.11+dfsg-2

MX518 Gaming Mouse
     Device path  : /dev/hidraw1
     USB id       : 046d:C08E
     Codename     : MX518
     Kind         : mouse
     Protocol     : HID++ 4.2
     Report Rate : 1ms
     Serial number:
     Model ID:      C08E00000000
     Unit ID:       31384706
          Firmware: U1  40.00.B0004
        Bootloader: BOT 93.00.B0001
     Supports 16 HID++ 2.0 features:
         0: ROOT                   {0000} V0
         1: FEATURE SET            {0001} V0
         2: DEVICE FW VERSION      {0003} V2
            Firmware: Firmware U1  40.00.B0004 C08E
            Firmware: Bootloader BOT 93.00.B0001 AAF0
            Unit ID: 31384706  Model ID: C08E00000000  Transport IDs: {'usbid': 'C08E'}
         3: DEVICE NAME            {0005} V0
            Name: MX518 Gaming Mouse
            Kind: mouse
         4: unknown:1E00           {1E00} V0    hidden
         5: unknown:1E22           {1E22} V0    internal, hidden
         6: unknown:1EB0           {1EB0} V0    internal, hidden
         7: ADJUSTABLE DPI         {2201} V1
            Sensitivity (DPI) (saved): 1600
            Sensitivity (DPI)        : 1600
         8: REPORT RATE            {8060} V0
            Report Rate: 1ms
            Report Rate (saved): 1ms
            Report Rate        : 1ms
         9: ONBOARD PROFILES       {8100} V0
            Device Mode: On-Board
            Onboard Profiles (saved): Profile 2
            Onboard Profiles        : Profile 2
        10: MOUSE BUTTON SPY       {8110} V0
        11: DFUCONTROL SIGNED      {00C2} V0
        12: unknown:1801           {1801} V0    internal, hidden
        13: DEVICE RESET           {1802} V0    internal, hidden
        14: CONFIG DEVICE PROPS    {1806} V0    internal, hidden
        15: unknown:18B1           {18B1} V0    internal, hidden
     Battery status unavailable.
```