Up to this point, I was just stepping through my programs using the button configuration I had set up initially. This allowed me to walk through the program at a rate of one clock cycle per button push. This was helpful in the initial development, but very quickly became impractical, as more complex programs took many tens of hundreds of clock cycles to do a simple subroutine or larger instruction. I needed to make some kind of adjustable clock that would be able to go into the low kilohertz range. The 555 timer was very useful in this.

![](https://github.com/mxazfar/6502-Computer/blob/main/555%20Astable%20Configuration.png)

This is the astable configuration of the 555 timer that was taken from the datasheet, which can be found [here](https://www.ti.com/lit/ds/symlink/lm555.pdf). This effect is achieved from the repeated charging and discharging of the capacitor through the resistors R<sub>A</sub> and R<sub>B</sub>. 

```
T = 0.693(Ra + 2Rb)C
``` 

The equation above, found from the datasheet, can be used to calculate the period of the generated square wave. Based on this equation and the nature of the circuit shown above, it can be inferred that replacing resistor R<sub>A</sub> with a potentiometer would give us a variable clock with the frequency adjustable based on the resistance of the potentiometer. In order to ensure that R<sub>A</sub> is never zero, I decided to put a smaller resistor in series with the potentiometer.

The values of R<sub>B</sub> and the capacitance C are arbitrary, as the clock is variable and is meant to step into the kilohertz range. According to the datasheet, the chip is capable of going into the hundreds of kilohertz and low megahertz range, so finding an appropriate RC combination shouldn't be that difficult.

The schematic below shows my configuration of the 555 timer. 

![](https://github.com/mxazfar/6502-Computer/blob/main/Variable%20555%20Configuration.png)

Since I'm building everything on breadboards for prototyping, I decided to dedicate a board for the variable and step clock. For stepping, I used the button configuration that I've had up to now. For variable, I used the circuit above, with pin 3 as the output. I had a jumper tied from the PHI2 pin on the processor to whichever clock I was using at the time. This made it so I didn't need to use as much hardware and saved both time and money. 

Now that I had a clock that could help me run through more complex programs, I needed to set my goals accordingly. My next goal was to write efficient code that can interface with the LCD display module and print something. Efficient code meant that I would likely need conditional branch instructions and other instructions that would need to use the stack. 

Looking at the datasheet for the 6502, the stack is located in addresses 0x0100 through 0x01FF. This address space wasn't included in the ROM or the VIA, so it overlapped into the RAM address space. In order to use the stack and conditional jump instructions, I needed to set up my RAM on the hardware end. The pinout for the RAM chip I'm using can be seen below. 

![](https://github.com/mxazfar/6502-Computer/blob/main/RAM%20Pinout.png)

This has the exact same pinout as the EEPROM, which made my breadboarding business a lot easier. The only challenge I had was to ensure that the chip was only active and outputting data when it was being addressed. For my memory map, RAM is located in 0x0000 through 0x3FFF. The end of the address space, 0x4000, is 0b0100000000000000. This meant that I only needed to check the last two bits of the address to ensure that they were both set accordingly. In this case, I needed them both to be set to zero. 