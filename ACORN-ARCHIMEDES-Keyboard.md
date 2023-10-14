# ACORN ARCHIMEDES Keyboard

# Protocol
- A3000 Technical Reference Manual p.14 https://chrisacorns.computinghistory.org.uk/docs/Acorn/Manuals/Acorn_A3000TRM.pdf
- IOC Datasheet p.11
https://bitsavers.org/pdf/acorn/IOC_Datasheet_Sep86.pdf

## KART
## IOC


# Pinouts
Mini-DIN-6P (NOT compatible to PS/2)

    Mini-DIN-6P female socket from the front:
      ,--_--.       1: Reset
     / o6 5o \      2: NC
    | o4   3o |     3: GND
     - 2o o1 -      4: 5V
      `-___-'       5: In(from keyboard)
                    6: Out(to keyboard)

![](https://i.imgur.com/8XQgdCq.png)

[A300 Service Manual p.67](https://www.retro-kit.co.uk/user/custom/Acorn/32bit/A310/manuals/Acorn-A300-ServiceManual.pdf)

## Reset pin
Reset pin indicates that reset button on keyboard is pushed by user. This is pulled down to ground and used to reset chips on system.

## NC pin
Notice that this pin is given 12V on system according to schematics. A300 Keytronic keyboard is not connected to the pin.

[A300 Service Manual p.126](https://www.retro-kit.co.uk/user/custom/Acorn/32bit/A310/manuals/Acorn-A300-ServiceManual.pdf)


# Resources
- Acorn Manuals
https://chrisacorns.computinghistory.org.uk/docs/Acorn/Manuals/Manuals.html

- Bitsavers
https://bitsavers.org/pdf/acorn/