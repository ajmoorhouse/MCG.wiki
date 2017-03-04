## Arduino-based Eurorack clock generator with 3 x dividers/multipliers

* Use [David Haillant's Eurorack stripboard](https://www.tindie.com/products/dhaillant/eurorack-stripboard-pcb/)
* There is space on these for 5 pots or jacks
* Stripboard is used for the 5 pots; jacks & LEDs panel-mounted and hand-wired.
* 6HP

## Controls
* **Pot 1:** clock speed coarse 
* **Pot 2:** clock speed fine
* **Pot 3, 4, 5:** dividers/multipliers - CCW for divide, noon to duplicate master, CW for multiply.
* **Pushbutton**: start/stop
* **Jack 1:** master clock
* **Jack 2, 3, 4:** divided/multiplied clock
* **LED 1, 2, 3, 4:** visual clock indicator (2, 3 & 4 possibly bi-colour: green for mult, red for divide)

## Issues and questions
1. An Arduino Nano can just about fit on the stripboard
1. Nano accepts 12v in VIN
1. Nano provides 5v for pots (can test when powered by USB - don't connect Eurorack power at the same time though)
1. Can the LEDs be "serialised" with the clock pulse?