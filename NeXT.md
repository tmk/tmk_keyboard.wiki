
# NeXT Keyboard Protocol Signal
57.25us per unit 
- https://github.com/tmk/tmk_keyboard/issues/704

## Keyboard to Host
### IDLE

         0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    ____                   ___                   ______
        \_________________/   \_________________/
                  9         2          9

### KEY

          0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
     ____   _________________   _   _______________   __
         \_/_______________X_\_/ \_/_____________/ \_/
            0 1 2 3 4 5 6 7 F       a b c d e f g

    Keycode: bit0-7 / F: 0(pressed), 1(released)
    
    Modifier state: 0(off), 1(on)
        a: Control
        b: L-Shift
        c: R-Shift
        d: L-Command
        e: R-Command
        f: L-Alt
        e: R-Alt


## Host to Keyboard
### QUERY

         0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    ____           _       ____
        \_________/ \_____/
             5     1   3

### SET_LED

         0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    ____                   _____   ___               __
        \_________________/     \_/___\_____________/
                  9          3   1 L R       7

    LED state: 0(off), 1(on)
    L: Left LED
    R: Right LED


### RESET
         0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
    ____   _______   ___________                     __
        \_/       \_/           \___________________/
         1    4    1      6              10   


