# TMK PC98-USB Converter
The converter allows PC98 keyboard to be connected to modern computer with USB interface.

Buy prebuilt converter here to support: https://geekhack.org/index.php?topic=72052.0

Discussion thread: https://geekhack.org/index.php?topic=110094.0

## Firmware source code
https://github.com/tmk/tmk_keyboard/tree/master/converter/pc98_usb

## Keymap Editor
https://www.tmk-kbd.com/tmk_keyboard/editor/unimap/?pc98_usb

Default mapping:
```
,---.,---. ,------------------------.,------------------------.    ,------------------------.
|   ||PrS| | F1 | F2 | F3 | F4 | F5 || F6 | F7 | F8 | F9 | F10|    | F11| F12| F13| F14| F15|
`---'`---' `------------------------'`------------------------'    `------------------------'
,-------------------------------------------------------------.   -------.  ,---------------.
| Esc|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0|  -|  =|JPY|Bspc|  |Ins|Del|  |Hom|End|  -|  /| 
|-------------------------------------------------------------|  |-------|  |---------------|
| Tab  |  Q|  W|  E|  R|  T|  Y|  U|  I|  O|  P|  [|  ]|      |  |PgD|PgU|  |  7|  8|  9|  *| 
|-------------------------------------------------------`Enter|  |-------|  |---------------|
|Ctl|Cap|  A|  S|  D|  F|  G|  H|  J|  K|  L|  ;|  '|  \|     |  |  Up   |  |  4|  5|  6|  +| 
|-------------------------------------------------------------|,-----------.|---------------|
| Shift   |  Z|  X|  C|  V|  B|  N|  M|  ,|  .|  /| RO| Shift ||Lef|Mut|Rig||  1|  2|  3|  =| 
`-------------------------------------------------------------|`-----------'|---------------|
    |Kana|Gui|Alt|MHEN|       Space              |HENK|Gui|App|  | Down  |  |  0|  ,|  .|Ent| 
    `---------------------------------------------------------'  `-------'  `---------------'
```

Stop key is assigned to [Magic key](https://github.com/tmk/tmk_keyboard/wiki#magic-commands-for-debug).

[PC/AT mapping](https://www.tmk-kbd.com/tmk_keyboard/editor/unimap/?pc98_usb#456C4oOW4Kmg6biL5oKGcOOOiNeA5rWM4YaA7LCD5oCG6ICG5oiK7IG247Gw1oDtqIXmgLDviIjOgOiEuOykq+KziOCmjOi4suuSs+2Ai+qBneGZguGTi+uLhe2+iee5ve+oj+6wv+q1vui3uuGfou2+u+e5nOeCkeyWkueonOiJs+CmoOSco+exjuWjp+aOi+uUku2Tu+WQluqYluqWpuqRpuqQpuqcpuuap+aaou6Ep+qPp+qQlOShpOaepemcsOKep+aeou6PgeKPg+6PhOGKpuuPheqPhOaPhOKPgeaPh+aPgu6coeKEpeafleqcpuGcou6xpOqAp+KFp+Kdp+KDpuuVp+avoO60peaWpeaRpeaQpeaFp+aroO6EoO6PoO6QkO6YkO6WoO6CkumDpOKDoeaDp+aDoOS7o+6XhuGLguKYleaHruS4k+a0o+a6sO+jveyFpeyRou6AlOW4guOqh+Supd+p4oar5KGN7Y2F5pqz5KOI7KK76Kit4aqI7JKj6rKY6bG64ryR6LuH7oqJ66KC5ZKE6bGI6pWY7KaU6amp4qSe5KGn7oyJ6LKW5Zi66auI7p6J4YSc7amZ4aab7KWn74m54LKh5IK46aiu4ZSz7aWi6YW064mS5KKU7K+R5bKp47Sp5YKr6Z6r6Zaa76W26rWb6qeG4qiN57Kd5Zqu7pGr45Ga4LSq7rCZ6qmf6q636a2N7Jqq5I6l7Ymr55i66req7r2865+T4qa256md77uh5KGg5Zic7py74rWR7q2M5p+X4a+354yd56u35oah44Cf5LqH44+h7rOk5qC94b+P5aqT6qa25oW+45mb75un5qSR7quV54GX5bKk7ZyF5bKA4r6Q)


## Connection order
Converter doesn't support hotplugging basically due to limitation of PC-9801 keyboard.
You will have to connect keyboard with converter first, and then plug them into USB port.

PC-9801V requires for host to send any command before starting to send scan code.

## Key repeating
For older PC98 keyboards key repeating is controlled by keyboard, not computer. This means changing repeating rate on computer won't work well and repeating can stutter.

Newer PC98 keyboards have 'inhibit key repeating' feature and won't suffer from this problem.

Issues: [#666](https://github.com/tmk/tmk_keyboard/issues/666), [#715](https://github.com/tmk/tmk_keyboard/issues/715)


# PC98 Keyboard Protocol

## Interface
```
On host/converter:
    8Pin mini DIN
       ___ ___
      /  |_|  \
     / 8  7  6 \
    | 5    4  3 |
     \_ 2   1 _/
       \_____/
     (receptacle)

    Pin mini DIN        AVR Pins on TMK converter
    ---------------------------------------------
    1  ~RST(TXD)        PD3
    2   GND             GND
    3  ~RDY             PD4
    4   RXD             PD2
    5  ~RTY             PD1
    6   NC
    7   NC
    8   5V              VCC

```

The converter doesn't need external pull-up resisters usually but having them on all of four lines won't hurt and can avoid unexpected behaviour at powerup phase.

TODO: Check keyboard and host side schematic.

### Signal
Asynchronous, Positive logic, 19200baud, Least bit first

- DATA - high at idle
- ~RDY - 0:Ready
- ~RTY - 0:Retry/Resend
- ~RST - 0:Reset

Data format: 1 start bit, 8 data bit, odd parity, 1 stop bit

#### RDY
PC98 host keeps RDY line high to prevent keyboard from sending data while processing.

PC-9801V keyboard requires RDY pulse as acknowledgement from host, it doesn't next data without this. Dboard doesn't need this.

- https://archive.org/stream/PC9800TechnicalDataBookHARDWARE1993/PC-9800TechnicalDataBook_HARDWARE1993#page/n359
- https://radioc.web.fc2.com/column/pc98bas/pc98kbdio_en.htm

## Commands
http://www.webtech.co.jp/company/doc/undocumented_mem/io_kb.txt

```
response from keyboard:

    FAh: ACK
    FCh: NACK
    FBh: Not Ready?(Undocumented)
```
FBh: https://geekhack.org/index.php?topic=110094.msg3164367#msg3164367

Apparently, you need to receive extra byte when receiving FBh response. Confirmed with PC-9801-119(CMP-6D1Y7).
https://geekhack.org/index.php?topic=110094.msg3164441#msg3164441


### LED control
`9Dh 7xh`

    second byte:
    0111 xxxx
         |||`- NumLock
         ||`-- ?
         |`--- CapsLock
         `---- Kana

- Dboard has LEDs and replies with FA to 9D command but ignore it. The LED indicates just its internal states. 
- PC-9801V has no LEDs and doesn't accept LED command. It replys with 9D to 9D command.


### Inhibiting key repeating
`0x9C 0x70`

This inhibits some keyboards from repeating keys.

- [PC-9801 to PS/2 Keyboard Adaptor 'GKA-98AT' Ver1.28(asm code)](http://www.tsp.ne.jp/~sawada/mago/src/gka98at.asm)

Old keyboards do not recognize the command at all, some reply with ACK but cause no effect.
- PC-9801V keyboard does not support the command, it just replies with same code(0x9C).
- Dboard sono1 recognizes the command but it does not stop repeating. It applies with 0xFA(ACK) even to unsupported command apparently.
- Raku Raku keybaord supports this.

This inhibiting feature seems to be supported only by newer keyboards.
- https://ixsvr.dyndns.org/usb2pc98#i-6

### Enabling Windows/Menu key
`0x95 0x03`

This enables Windows and Menu key on PC-9821 keyboards. Confirmed with PC-9801-119(CMP-6D1Y7).

```
PC-9801V: Not supported
TMK:b604da/LUFA:d6a7df

Keyboard Type: s9F r009F [OLD]
Inhibit Repeat: s9C r009C 
Enable Winkey: s95 r0095 
USB configured.
```

```
Dboard sono1: Seems to recognze but without Windows key
TMK:b604da/LUFA:d6a7df

Keyboard Type: s9F rFFFF [OLD]
Inhibit Repeat: s9C r00FA s70 r00FA 
Enable Winkey: s95 r00FA s03 r00FA 
USB configured.
```

CMP-6D1Y7: New type and Windows key is enabled
```
TMK:6a6c07/LUFA:d6a7df

Keyboard Type: s9F r00FA r00A0 r0080 [NEW]
Inhibit Repeat: s9C r00FA s70 r00FA
Enable Winkey: s95 r00FA s03 r00FA
USB configured.
```
https://geekhack.org/index.php?topic=110094.msg3164146#msg3164146


## Scan Codes
### PC-9801
```
,---.,---. ,------------------------.,------------------------.    ,------------------------.
| 60|| 61| | 62 | 63 | 64 | 65 | 66 || 67 | 68 | 69 | 6A | 6B |    | 52 | 53 | 54 | 55 | 56 |
`---'`---' `------------------------'`------------------------'    `------------------------'
,-------------------------------------------------------------.  ,-------.  ,---------------.
| 00 | 01| 02| 03| 04| 05| 06| 07| 08| 09| 0A| 0B| 0C| 0D| 0E |  | 38| 39|  | 3E| 3F| 40| 41|
|-------------------------------------------------------------|  |-------|  |---------------|
|  0F  | 10| 11| 12| 13| 14| 15| 16| 17| 18| 19| 1A| 1B|      |  | 36| 37|  | 42| 43| 44| 45|
|-------------------------------------------------------`  1C |  |-------|  |---------------|
| 74| 71| 1D| 1E| 1F| 20| 21| 22| 23| 24| 25| 26| 27| 28|     |  |   3A  |  | 46| 47| 48| 49|
|-------------------------------------------------------------|,-----------.|---------------|
|   70    | 29| 2A| 2B| 2C| 2D| 2E| 2F| 30| 31| 32| 33| 70/7D || 3B| 5E| 3C|| 4A| 4B| 4C| 4D|
`-------------------------------------------------------------'`-----------'|---------------|
    | 72 | 77| 73| 51 |        34                | 35 | 78| 79|  |   3D  |  | 4E| 4F| 50| 1C|
    `---------------------------------------------------------'  `-------'  `---------------'
5E: HOME on PC98XL keyboard
79: ALT on DIGITAL WAVE Dboard
77,78,79: Left Win, right Win and Application on PC-9821 keyboard

,---.,---. ,------------------------.,------------------------.    ,------------------------.
|Stp||Cpy| | F1 | F2 | F3 | F4 | F5 || F6 | F7 | F8 | F9 | F10|    | F11| F12| F13| F14| F15|
`---'`---' `------------------------'`------------------------'    `------------------------'
,-------------------------------------------------------------.   -------.  ,---------------.
| Esc|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0|  -|  =|JPY|Bspc|  |Ins|Del|  |Hom|Hlp|  -|  /|
|-------------------------------------------------------------|  |-------|  |---------------|
| Tab  |  Q|  W|  E|  R|  T|  Y|  U|  I|  O|  P|  [|  ]|      |  |RUp|RDn|  |  7|  8|  9|  *|
|-------------------------------------------------------`Enter|  |-------|  |---------------|
|Ctl|Cap|  A|  S|  D|  F|  G|  H|  J|  K|  L|  ;|  '|  \|     |  |  Up   |  |  4|  5|  6|  +|
|-------------------------------------------------------------|,-----------.|---------------|
| Shift   |  Z|  X|  C|  V|  B|  N|  M|  ,|  .|  /| RO| Shift ||Lef| ^3|Rig||  1|  2|  3|  =|
`-------------------------------------------------------------|`-----------'|---------------|
    |Kana|Gui|GRP|NFER|       Space              |XFER|Gui| ^2|  | Down  |  |  0|  ,|  .| ^1|
    `---------------------------------------------------------'  `-------'  `---------------'
^1: Enter on keypad is identical to Enter on alphanumeric portion
^2: ALT on DIGITAL WAVE Dboard while Menu on PC-9821 keyboard
^3: HOME on PC98XL keyboard
^4: CAPS and Kana are locking keys, either mechanically or by firmware emulation
```

|PC98            |PC/AT             |
|----------------|----------------  |
|ROLL UP         |PgDn              |
|ROLL DOWN       |PgUp              |
|HOME CLR        |Home              |
|HELP            |End               |
|STOP            |Pause/Break       |
|COPY            |Print Screen      |
|GRPH            |Alt               |
|XFER            |変換              |
|NFER            |無変換            |
|vf1             |F11               |
|vf2             |F12               |
|vf3             |Num Lock          |
|vf4             |Scroll Lock       |
|vf5             |半角/全角 Grave   |

- [Scan Codes](https://archive.org/stream/PC9800TechnicalDataBookHARDWARE1993/PC-9800TechnicalDataBook_HARDWARE1993#page/n167)
- [Scan Codes(Win, App)](https://web.archive.org/web/20230817001956/ixsvr.dyndns.org/wp-content/uploads/2020/10/PC-9821W_CODE.png)


### PC-9821
```
,---.,---.,------------------------.,------------------------.,------------------------.
|Stp||Cpy|| f1 | f2 | f3 | f4 | f5 || f6 | f7 | f8 | f9 | f10|| vf1| vf2| vf3| vf4| vf5|
`---'`---'`------------------------'`------------------------'`------------------------'
,---------------------------------------------------------------------.,---------------.
| Esc|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0|  -|  =|JPY|Bspc|Ins|Del||Hom|Hlp|  -|  /|
|-------------------------------------------------------------|-------||---------------|
| Tab  |  Q|  W|  E|  R|  T|  Y|  U|  I|  O|  P|  [|  ]|      |RUp|RDn||  7|  8|  9|  *|
|-------------------------------------------------------`Enter|-------||---------------|
|Ctl|Cap|  A|  S|  D|  F|  G|  H|  J|  K|  L|  ;|  '|  \|     |  Up   ||  4|  5|  6|  +|
|-------------------------------------------------------------|-------||---------------|
| Shift   |  Z|  X|  C|  V|  B|  N|  M|  ,|  .|  /| RO| Shift |Lef|Rig||  1|  2|  3|  =|
`-------------------------------------------------------------|-------||---------------|
    |Kan|Gui|GRP| XFER|       Space             | NFER|Gui|App| Down  ||  0|  ,|  .|Ent|
    `-----------------------------------------------------------------'`---------------'
```

https://nkmm.org/yagura/kbd/98w/98w.jpg


### PC-PTOS KBDP03 PC-9801-114
Not confirmed.
```
,-------------------------------------------------------------------------------------------.
| 73| 62| 63| 64| 65| 66| 67| 68| 69| 6A| 6B| 52| 53| 54| 55| 56| 36| 37|   |   |   |   |   |
`-------------------------------------------------------------------------------------------'
,-------------------------------------------------------------. ,-------.  ,-------------------.
| 00 | 01| 02| 03| 04| 05| 06| 07| 08| 09| 0A| 0B| 0C| 0D| 0E | | 38| 39|  | 3F| 3E| 61| 40| 60|
|-------------------------------------------------------------| |-------|  |-------------------|
|  0F  | 10| 11| 12| 13| 14| 15| 16| 17| 18| 19| 1A| 1B|      | |   3A  |  | 42| 43| 44|   | 41|
|-------------------------------------------------------`  1C | |-------|  |-------------------|
| 74| 71| 1D| 1E| 1F| 20| 21| 22| 23| 24| 25| 26| 27| 28|     | | 3B| 3C|  | 46| 47| 48|   | 45|
|-------------------------------------------------------------| |-------|  |-------------------|
|   |  70 | 29| 2A| 2B| 2C| 2D| 2E| 2F| 30| 31| 32| 33| 70/7D | |   3D  |  | 4A| 4B| 4C|   | 4D|
|-------------------------------------------------------------| |-------|  |-----------| 1C|---|
|   |       |   51  |     34    |   35  |       |   72    |   | |       |  | 4E| 4F| 50|   | 49|
`-------------------------------------------------------------' `-------'  `-------------------'

,-------------------------------------------------------------------------------------------.
|FNC| F1| F2| F3| F4| F5| F6| F7| F8| F9|F10|F11|F12|F13|F14|F15|F16|F17|F18|F19|F20|F21|F22|
`-------------------------------------------------------------------------------------------'
,-------------------------------------------------------------. ,-------.  ,-------------------.
| Esc|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0|  -|  ^|JPY|Bskp| |Skp|Rst|  |Hlp|Hom|Cpy|  =|Stp|
|-------------------------------------------------------------| |-------|  |-------------------|
| Tab  |  Q|  W|  E|  R|  T|  Y|  U|  I|  O|  P|  @|  [|      | |  Up   |  |  7|  8|  9| II|  /|
|-------------------------------------------------------`Enter| |-------|  |-------------------|
|Ctl|Cap|  A|  S|  D|  F|  G|  H|  J|  K|  L|  ;|  :|  ]|     | |Lef|Rig|  |  4|  5|  6|  I|  *|
|-------------------------------------------------------------| |-------|  |-------------------|
|SW1|Shift|  Z|  X|  C|  V|  B|  N|  M|  ,|  .|  /| RO| Shift | | Down  |  |  1|  2|  3|   |  -|
|-------------------------------------------------------------' |-------|  |-----------|Ent|---|
|SW2| Eisu  | MHEN  |    Space  | HENK  | HIRA  | KANA    |Z/H| | Exec  |  |  0|000|  .|   |  +|
`-------------------------------------------------------------' `-------'  `-------------------'
```



# PC98 Keyboards
Many of PC98 keyboards seem to have NKRO ability. PC-9801V, Dboard sono1 and 

- PC-9801 First Gen. (DIN-8P, not Mini-DIN)
- PC-9801 Keyboard (dark cable, without NFER)
- PC-9801V Keyboard
- [PC-9801C Keyboard](https://radioc.web.fc2.com/column/pc98bas/ptpc98kbdcv.htm)
- [PC-9801R Keyboard](https://radioc.web.fc2.com/column/pc98bas/ptpc98kbdra.htm)
- [PC-9801-106](https://support.nec-lavie.jp/support/product/data/spec/acb/95010028-1.html) - 標準キーボード
- [PC-9801-114 KBDP03 PC-PTOS](https://imgur.com/a/3Zq7nyV) - [PC-PTOS specific keys are not supported](https://support.nec-lavie.jp/support/product/data/spec/acb/95074002-1.html) by TMK PC98-USB converter at this point.
- PC-9801-115 文豪DPキーボード - not confirmed.
- [PC-9801-116](https://support.nec-lavie.jp/support/product/data/spec/acb/95070008-1.html) - looks like PC/AT 106 keyboard without Windows key
- [PC-9801-119](https://support.nec-lavie.jp/support/product/data/spec/acb/95110065-1.html) - 標準キーボード（９５）with Windows and Menu key for PC-9821 - labeled as CMP-6D1Y7, CMP-6D0Y7
- [NEC PC-9801-98-S02 楽々キーボード - raku raku keyboard](https://deskthority.net/photos-f62/nec-pc-9801-98-s02-t5212.html)
- [NEC FC-9801-KB6](https://github.com/tmk/tmk_keyboard/issues/666)
- PC-9801N-23 TEN KEYBOARD
- [ELSA Notekey 106](https://github.com/tmk/tmk_keyboard/issues/715#issuecomment-1015877835)
- EPSON PCKB4, 5, 6, 7, 8, 9, 10

## Digital Wave Dboard sono1
- [Digital Wave Dboard sono1](https://i.imgur.com/bmZ7V8Z.jpg)
- [ASCII ASKeyboard sono1](https://okiraku-camera.tokyo/blog/?p=8622)

The keyboard has slide switch on right side to select between three modes. Two of them for NICOLA(Thumb-shift) and the last one is JIS.

In NICOLA modes the two space bars in the center are hard-coded for Thumb-shift Japanese input and it is impossilbe to remap them. The right sapce bar acts just as sapce and it can be remapped. You can use Thumb-shift function by selecting 'Kana' as input mode in Japanese IME settings on your computer, instead of 'Romaji'.

In JIS mode all of the three space bars act just as space. They are logically identical key, you can remap them but all of them act in same way. 

All LEDs on this board are controlled internally and cannot be changed from host.


## PC9801-116
Key legend difference with PC-9801-106:
|PC9801-116   |PC98      |
|-            |-         |
|End          |HELP      |
|Page Up      |ROLL DOWN |
|Page Down    |ROLL UP   |
|Pause        |STOP      |
|変換          |XFER      |
|Alt          |GRPH      |
|Print Screen |COPY      |
|F11          |vf1       |
|F12          |vf2       |
|Num Lock     |vf3       |
|Scroll Lock  |vf4       |
|半角/全角     |vf5       |

These keys are specific to PC-9801-116. Scan codes for them are unknown.(TODO)
- 右CTRL
- 右Atl

https://support.nec-lavie.jp/support/product/data/spec/acb/95070008-2.html



# PC98-NX USB keyboard
PC98-USB Converter does not support PC98 keyboards. You can use [USB-USB converter](https://geekhack.org/index.php?topic=69169.0), instead.

```
,---.,---. ,-------------------.,-------------------.,-------------------.                                             
|Stp||Cpy| | f1| f2| f3| f4| f5|| f6| f7| f8| f9|f10||vf1|vf2|vf3|vf4|vf5|                                             
`---'`---' `-------------------'`-------------------'`-------------------'                                             
,-------------------------------------------------------------.  ,-------.  ,---------------.                          
| Esc|  1|  2|  3|  4|  5|  6|  7|  8|  9|  0|  -|  =|JPY|Bspc|  |Ins|Del|  |Hom|Hlp|  -|  /|                          
|-------------------------------------------------------------|  |-------|  |---------------|                          
| Tab  |  Q|  W|  E|  R|  T|  Y|  U|  I|  O|  P|  [|  ]|      |  |RUp|RDn|  |  7|  8|  9|  *|                          
|-------------------------------------------------------`Enter|  |-------|  |---------------|                          
|Ctl|Cap|  A|  S|  D|  F|  G|  H|  J|  K|  L|  ;|  '|  \|     |  |  Up   |  |  4|  5|  6|  +|                          
|-------------------------------------------------------------|  |-------|  |---------------|                          
| Shift   |  Z|  X|  C|  V|  B|  N|  M|  ,|  .|  /| RO| Shift |  |Lef|Rig|  |  1|  2|  3|  =|                          
|-------------------------------------------------------------|  |-------|  |---------------|                          
|Kana |Gui| GRPH| XFER|       Space             | NFER|Gui|App|  | Down  |  |  0|  ,|  .|Ent|                          
`-------------------------------------------------------------'  `-------'  `---------------'
```

https://ja.wikipedia.org/wiki/PC98-NX%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA#%E6%A6%82%E8%A6%81

#### PK-KB002
- https://imgur.com/a/VDwXr2g

#### PK-KB011
- https://tfmt.saleparts.top/index.php?main_page=product_info&products_id=17298
- https://sairama.livedoor.blog/archives/9746510.html


# References
- [Technical DataBook - Keyboard Protocol](https://archive.org/stream/PC9800TechnicalDataBookHARDWARE1993/PC-9800TechnicalDataBook_HARDWARE1993#page/n151)
- [Technical DataBook - Keyboard Interface](https://archive.org/stream/PC9800TechnicalDataBookHARDWARE1993/PC-9800TechnicalDataBook_HARDWARE1993#page/n355)
- [Keyboard Interface & Commands](http://www.webtech.co.jp/company/doc/undocumented_mem/io_kb.txt)


## Other Conveters
- [PC-9801キーボード→USB 変換器](https://www.okqubit.net/kbd98usb/)
- [GKA-98AT](http://www.tsp.ne.jp/~sawada/mago/c_gka98at.htm) | [ASM Code](http://www.tsp.ne.jp/~sawada/mago/src/gka98at.asm)
- http://ixsvr.dyndns.org/usb2pc98
