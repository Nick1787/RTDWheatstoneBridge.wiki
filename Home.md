Welcome to the RTDWheatstoneBridge wiki!

## DEPENDENCIES
[[LUT|https://github.com/Nick1787/LUT]] - The RTD's resistive characteristics (Ohms vs degC) is implemented as a lookup table.

## Circuit Design
### Basic Bridge Design
A basic wheatstone bridge only requires R2, R3 and R4.  This type standard bridge design is documented in detail [[here|https://en.wikipedia.org/wiki/Wheatstone_bridge]].  

### Op Amp
The OpAmp is optional and included for two functions.
   (1) Remove the common voltage to reference the output voltage to ground.
   (2) Provide amplification to give a large voltage per degC.
