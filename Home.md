Welcome to the RTDWheatstoneBridge wiki!

## DEPENDENCIES
[[LUT|https://github.com/Nick1787/LUT]] - The RTD's resistive characteristics (Ohms vs degC) is implemented as a lookup table.

## Circuit Design
**Basic Bridge Design**
A basic wheatstone bridge only requires R2, R3 and R4.  This type standard bridge design is documented in detail [[here|https://en.wikipedia.org/wiki/Wheatstone_bridge]].  

**Op Amp**
The OpAmp is optional and included for two functions.
   (1) Remove the common voltage to reference the output voltage to ground.
   (2) Provide amplification to give a large voltage per degC.

**Rs**
The shift resistor, Shifts the detected RTD resistances such that the bridge balance point (Vout = 0) occurs at a different resistance.  This allows the bridge to output a positive voltage at, or near, the bridge balance point.

This is especially useful in RTD sensing applications.  Typically, RTD bridges are designed to balance when the RTD resistance is at it rated condition (degC = 0 at 100 Ohm, pr degC = 0 at 1000 Ohm).  Adding a shift resistor allows the bridge to output a positive voltage when the RTD temperature is 0 degC, and slightly negative, making it easier to sense temperatures at/below 0.