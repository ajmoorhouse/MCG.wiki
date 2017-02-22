## Arduino-based Eurorack clock generator with 3 x dividers/multipliers

Using David Haillant's Eurorack stripboard https://www.tindie.com/products/dhaillant/eurorack-stripboard-pcb/

## Controls
1. Pot 1: clock speed coarse 
1. Pot 2: clock speed fine
1. Pot 3, 4, 5: dividers/multipliers - CCW for divide, noon to duplicate master, CW for multiply.
1. Start/stop pushbutton
1. Jack 1: master clock
1. Jack 1, 2, 3: divided/multiplied clock
1. LED 1, 2, 3, 4: visual clock indicator (2, 3 & 4 possibly bi-colour: green for mult, red for divide)

## Issues and questions
1. Can an ATMega328 fit on the stripboard with all associated bits & pieces
1. Only need 5v from Eurorack power
1. Can the LEDs be "serialised" with the clock pulse?