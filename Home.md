## Arduino-based Eurorack clock generator with 3 x dividers/multipliers

* Using David Haillant's Eurorack stripboard https://www.tindie.com/products/dhaillant/eurorack-stripboard-pcb/
* Space on these for 5 pots or jacks
* Use the stripboard for the 5 pots, and just hand-wire the jacks & LEDs

## Controls
* **Pot 1:** clock speed coarse 
* **Pot 2:** clock speed fine
* **Pot 3, 4, 5:** dividers/multipliers - CCW for divide, noon to duplicate master, CW for multiply.
* **Pushbutton**: start/stop
* **Jack 1:** master clock
* **Jack 1, 2, 3:** divided/multiplied clock
* **LED 1, 2, 3, 4:** visual clock indicator (2, 3 & 4 possibly bi-colour: green for mult, red for divide)

## Issues and questions
1. Can an ATMega328 fit on the stripboard with all associated bits & pieces
1. Only need 5v from Eurorack power
1. Can the LEDs be "serialised" with the clock pulse?