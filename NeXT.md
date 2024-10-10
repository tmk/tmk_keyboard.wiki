# NeXT Keyboard Converter
With this converter you can use NeXT keyboard(non-ADB) on modern computer.

You can support this project by buying prebuilt TMK NeXT Keyboard Converter.
- Prebuilt converter: https://geekhack.org/index.php?topic=72052.0

TMK NeXT Keyboard Converter does not support mouse at this point.(2023-02)


## Souce Code
https://github.com/tmk/tmk_keyboard/tree/master/converter/next_usb

## Firmware Build

    make -f Makefile.unimap clean
    make -f Makefile.unimap
    make -f Makefile.unimap dfu

Edit `MCU` in Makefile for your own DIY converter.

For prebuilt TMK NeXT Keyboard Converter you can use Keymap Editor.


## Keymap Editor
You can remap keys with Keymap Editor for prebuilt TMK NeXT Keyboard Converter.

http://www.tmk-kbd.com/tmk_keyboard/editor/unimap/?next_usb


## Wiring
Connections to ATmega32U2/U4

    FROM(Pin3): PD0
    TO(Pin2):   PD1
    PSW(Pin4):  PD4
    GND(Pin5):  GND
    VCC(Pin1):  VCC



# NeXT Keyboard non-ADB
 https://deskthority.net/wiki/NeXT


## Pinouts
### Socket
            _____
     GND  / 5   4 \  PSW 
    FROM | 3     2 | TO
          |     1 |  VCC 
           `-----'
    FROM: keyboard to computer
    TO:   computer to keyboard
    PSW:  Power key

Power key line is normally high and is pulled to ground when pressed. PSW pin is needed to detect Power key unlike ADB.

![](https://archive.ph/yqzKJ/6a0c2cefbeb6913d0adea9c1692bbacc36b9d022.png)




### Cable inside keyboard

    +-----+
    |Black|\
    |Green|-\
    |Yello|--\--------  to computer via Mini-Din 5 plug
    |Orang|--/--------
    |Red  |-/
    |Brown|/
    +-----+
    Black:  FG
    Green:  GND
    Yellow: PSW(Power key)
    Orange: FROM Keyboard
    Red:    TO Keyboard
    Brown:  VCC



# NeXT Keyboard Protocol
- https://www.drak.org/proj/next-keyboard-protocol/
- https://web.archive.org/web/20040210004233/68k.org/~degs/nextkeyboard.html
- http://m0115.web.fc2.com/Library/img/next.jpg

- https://learn.adafruit.com/usb-next-keyboard-with-arduino-micro/research

## Signal timing
18958.3333baud(= 455kHz / 24), 52.7472us per bit 

- https://github.com/tmk/tmk_keyboard/issues/704
- https://journal.spencerwnelson.com/entries/nextkb.html


It is a kind of UART signal with 11-bit frame probably. 'X' part bit is unclear about its usage, not parity.

    1-start bit(0), 8-data bit(lsb-first), X(0/1), 1-stop bit(1)

or

    1-start bit(0), 9-data bit(lsb-first), 1-stop bit(1)

On 'SET_LED' command interval between first and second data can be varied.


## Keyboard to Host
### KEY events
Response to QUERY command

     ____   _______________   _   _______________   ____
         \_/_______________\_/ \_/_______________\_/
          S 0 1 2 3 4 5 6 F x T S a b c d e f g h x T

    0-6: keycode   / F: 0 when key is pressed, 1 when released
    a-g: modifiers / h: 0 when modifier state is changed, 1 when not changed

    Modifier state: 0(off), 1(on)
        a: Control
        b: L-Shift
        c: R-Shift
        d: L-Command
        e: R-Command
        f: L-Alt
        g: R-Alt


#### No event: 0x00, 0x00

    ____                   ___                   ______       
        \_________________/   \_________________/        
         S 0 1 2 3 4 5 6 F X T S a b c d e f g h X T


#### Key only event: 0xKK, 0x80
Key with no modifiers

     ____   _______________   _                 _   ____
         \_/_______________\_/ \_______________/ \_/
          S 0 1 2 3 4 5 6 F x T S a b c d e f g h x T

#### Key event with modifiers: 0xKK, 0xMM
Note that modifiers state is not changed(h=1)

     ____   _______________   _   _______________   ____
         \_/_______________\_/ \_/_______________\_/
          S 0 1 2 3 4 5 6 F x T S a b c d e f g h x T


#### Modifiers only event: 0x80, 0xMM
No other key is pressed

    ____                 _   _   _____________     ____
        \_______________/ \_/ \_/_____________\___/
         S 0 1 2 3 4 5 6 F x T S a b c d e f g h x T



#### Modifiers with key pressed: 0xKK, 0xMM
when modifiers is changed with a key already pressed

     ____   _____________     _   _____________     ____
         \_/_____________\___/ \_/_____________\___/
          S 0 1 2 3 4 5 6 F x T S a b c d e f g h x T


#### Modifiers with keycode released: 0xKK, 0xMM
when modifiers is changed with a key released. This cannot seem to be happened.

     ____   _______________   _    ____________     ____
         \_/_______________\_/ \__/____________\___/
          S 0 1 2 3 4 5 6 F x T S a b c d e f g h x T





## Host to Keyboard
### QUERY
0x10

    ____           _       ____
        \_________/ \_____/
         S 0 1 2 3 4 5 6 7 X T





### SET_LED
0x00, 0x0?

    ____                   _____   ___               __
        \_________________/     \_/___\_____________/
         S 0 1 2 3 4 5 6 7 X T   S L R 2 3 4 5 6 7 x T

    L: Left LED
    R: Right LED
    LED state: 0(off), 1(on)


### RESET
0xEF, 0x00

    ____   _______   ___________                     __
        \_/       \_/           \___________________/
         S 0 1 2 3 4 5 6 7 X T   S 0 1 2 3 4 5 6 7 x T



# Keyboard Scan code
```
,---------------------------------------------------------. ,-----------. ,---------------.
|Esc|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0|  -|  =|  BS | |VUp|Pwr|BrU| |`  |  =|  /|  *|
|---------------------------------------------------------| |-----------| |---------------|
| Tab |  Q|  W|  E|  R|  T|  Y|  U|  I|  O|  P|  [|  ]|  \| |VDn|   |BrD| |  7|  8|  9|  -|
|---------------------------------------------------------| `---'   `---' |---------------|
| Ctrl |  A|  S|  D|  F|  G|  H|  J|  K|  L|  ;|  '|Return|               |  4|  5|  6|  +|
|---------------------------------------------------------|     ,---.     |---------------|
| Shift  |  Z|  X|  C|  V|  B|  N|  M|  ,|  .|  /|  Shift |     |Up |     |  1|  2|  3|   |
|---------------------------------------------------------| ,-----------. |-----------|Ent|
|Alt  |Cmd  |              Space              | Cmd | Alt | |Lef|Dow|Rig| |      0|  .|   |
`---------------------------------------------------------' `-----------' `---------------'

,---------------------------------------------------------. ,-----------. ,---------------.
| 49| 4A| 4B| 4C| 4D| 50| 4F| 4E| 1E| 1F| 20| 1D| 1C|  1B | | 1A|*58| 19| | 26| 27| 28| 25|
|---------------------------------------------------------| |-----------| |---------------|
| 41  | 42| 43| 44| 45| 48| 47| 46| 06| 07| 08| 05| 04| 03| | 02|   | 01| | 21| 22| 23| 24|
|---------------------------------------------------------| `---'   `---' |---------------|
|  *57 | 39| 3A| 3B| 3C| 3D| 40| 3F| 3E| 2D| 2C| 2B|  2A  |               | 12| 18| 13| 15|
|---------------------------------------------------------|     ,---.     |---------------|
|   *56  | 31| 32| 33| 34| 35| 37| 36| 2E| 2F| 30|   *55  |     | 16|     | 11| 17| 14|   |
|---------------------------------------------------------| ,-----------. |-----------| 0D|
| *52 | *54 |              38                 | *53 | *51 | | 09| 0F| 10| |    0B | 0C|   |
`---------------------------------------------------------' `-----------' `---------------'
*: pseudo scan code
```

There are two variants for keyboard layout. Note that `Return` and `\` key are different.

https://www.nextcomputers.org/forums/index.php?topic=4918.msg29168#msg29168


# NeXT Mouse non-ADB
## Pinouts
- http://www.nextcomputers.org/NeXTfiles/Docs/Hardware/replacement_non-adb__mouse.pdf

![](https://i.imgur.com/31IXT1b.png?1)

Mouse is connected to keyboard and host queries to keyboard for mouse data.

# NeXT Keyboard Protocol for Mouse
- https://www.drak.org/proj/next-keyboard-protocol/

## Host to Keyboard
### QUERY

    ____   _       _       ____
        \_/ \_____/ \_____/
         S 0 1 2 3 4 5 6 7 X T

Not confirmed.

## Keyboard to Host
### MOUSE
Mouse event:

     ____   _______________   _   _______________   ____
         \_/_X_____________\_/ \_/_X_____________\_/
          S L 0 1 2 3 4 5 6 x T S R 0 1 2 3 4 5 6 x T

          L: Left Button        R: Right Button
          0-6: X-movement       0-6: Y-movement


0x00, 0x00: no event


# Resources
- NeXT Keyboard: https://deskthority.net/wiki/NeXT

## Keyboard Interface
- NeXT Computer(N1000) have non-ADB interface on Display(N4000).
- NeXTcube(N1000A) seems to have non-ADB interface on Display(N4000A).
- NeXTstation seems to have ADB interface on SoundBox and Display. 
- NeXTstation Turbo(N1100)
- NeXTstation Turbo Color(N1200)
- SoundBox(N4004)

- https://www.okqubit.net/machines/next.html

## MegaPixel Display
- https://apple.fandom.com/wiki/NeXT_MegaPixel_Display
- N4000A 17-inch monochrome
- N4001 17-inch color
- N4005 21-inch color
