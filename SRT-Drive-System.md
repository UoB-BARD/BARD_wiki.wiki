## AZ axis (left/right)
#### Current setup:
DC Motor - 69:1 gearbox (attached to motor) - 8 tooth gear - chain - 54 tooth gear - worm gear - 52 tooth gear - az axis\
This gives an overall 24219:1 gear ratio between motor and the az axis (4843800 full 1.8° steps per revolution).

#### Planned setup:
Replace DC motor with stepper motor.

## ALT axis (up/down)
#### Current setup:
Linear actuator connected to the dish directly.

#### Planned setup:
Stepper motor - 100:1 gearbox - 120:1 rotary table - alt axis\
This gives an overall 12000:1 gear ratio between motor and the alt axis (2400000 full 1.8° steps per revolution).

## Telescope controller
#### Needed features
* Encoder input (alt & az axes)
* Stepper drivers (or a way to output control signals)

#### OnstepX
Controller: https://www.jtwastronomy.com/products/jtw-manticore-official-onstep-controller-biss-c-encoder-edition \
Wiki: https://deepwiki.com/hjd1964/OnStep \
Cost: £127 (finished PCB) or £284 (PCB + controller) \

#### Astrogadgets