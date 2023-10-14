# Protocol
- [A3000 Technical Reference Manual](https://chrisacorns.computinghistory.org.uk/docs/Acorn/Manuals/Acorn_A3000TRM.pdf) p.14 
- [IOC Datasheet](https://bitsavers.org/pdf/acorn/IOC_Datasheet_Sep86.pdf) p.11


## KART
The protocol is essentially half duplex, so in normal operation the keyboard controller will not send a second byte until it has received an Ack.

## IOC

## Key Matrix
|R/C|  0|  1|  2|  3|  4|  5|  6|  7|  8|  9|  A|  B|  C|  D|  E|  F|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  0|ESC| F1| F2| F3| F4| F5| F6| F7| F8| F9|F10|F11|F12|PrS|Scr|Brk|
|  1| `~|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0| -_| =+|  £| BS|Ins|
|  2|Hom|PgU|NmL| P/| P*| P#|Tab|  Q|  W|  E|  R|  T|  Y|  U|  I|  O|
|  3|  P| [{| ]}| \||Del|Cpy|PgD| P7| P8| P9|  -|LCt|  A|  S|  D|  F|
|  4|  G|  H|  J|  K|  L| ;:| '"|Rtn| P4| P5| P6|  +|LSh|   |  Z|  X|
|  5|  C|  V|  B|  N|  M| ,<| .>| /?|RSh| Up| P1| P2| P3|Cap|LAl|Spc|
|  6|Ral|RCt|Lef|Dow|Rig| P0| P.|PEn|   |   |   |   |   |   |   |   |
|  7|SW1|SW2|SW3|   |   |   |   |   |   |   |   |   |   |   |   |   |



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