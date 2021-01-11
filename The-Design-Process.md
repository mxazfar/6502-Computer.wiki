Even though I used the same hardware, my process was different from Ben Eater's. I took a hierarchical and modular approach to the development of the computer, setting goals for myself and building those goals as I progressed through the build. 

## Understanding The Microprocessor

I spent a lot of time with the datasheet for the 6502. My first goal was to get it to predictably execute NOP instructions. In other words, my first goal was to sucessfully make it to do nothing. 

In order to read the values on the data and address bus of the 6502, I would need a logic analyzer. I didn't have the means to obtain such a tool, so I decided to follow Ben Eater's approach here and use an Arduino MEGA to read the values of the address and data bus. This board had the number of digital inputs required to capture the value of all 8 data lines and all 16 addresses. The exact setup and code can be found on Ben Eater's website. I don't intend to reinvent the wheel here, so I won't be going over that.

![alt text](https://github.com/mxazfar/6502-Computer/blob/main/W65C02S%20Pinout.png?raw=true)

The first thing I did after setting up my makeshift logic analyzer was connect power and ground to the IC on pins 8 and 21 respectively on the pinout diagram above. Connecting up my logic analyzer, I saw nothing, as expected. There were many pins on the IC that needed to be set for normal operation.

### Initial Hardware Configuration

First off, I needed to give the MPU a clock signal. I planned on using a one megahertz crystal oscillator for the clock; this would prove to be way too fast to be picked up by my logic analyzer, so I decided to cheaply hook up a button to the clock input to step through the program. The PHI2 pin on the MPU is the input for the clock cycle. The datasheet gives us the following information regarding the pin.

>Phase 2 In (PHI2) is the system clock input to the microprocessor internal clock. During the low power Standby Mode, PHI2 can be held in either high or low state to preserve the contents of internal registers since the microprocessor is a fully static design.

This means that I could step through the MPU's program execution and observe the results slowly. After this, I took a look at the interrupt pins on the chip. The interrupt request line (IRQB) and the nonmaskable interrupt (NMIB) are both used to trigger interrupt events. These are active low signals; leaving the values floating could result in the processor continuously calling interrupts, so I decided to tie these pins high. 

Lastly, I tied the RDY, BE and RESB pins high as well. RDY allows the processor to run, BE allows the data and address busses to output their values, and RESB is used to reset the processor. 

After this, I powered the MPU back up and read the values off of the busses. Stepping through the clock, I saw what I expected. The microprocessor was hopping around and accessing various different addresses and reading and writing various different data. This is likely because there was no program; the MPU turned on, and executed the first instruction it read on the data lines. 

Looking through the datasheet, I found the machine code for the NOP instruction to be 0xEA. In binary, this translates to 0b11101010. I tied the data lines from D7 down to D0 through resistors to these values. After powering the MPU back on, I had accomplished my first goal. The processor was just walking through the address space of the computer. This is because the NOP instruction on the 6502 just tells it to check the next instruction. Tieing the data bus to 0xEA made the entire computer do nothing. The instruction took two clock cycles. This makes sense according to the datasheet. 

The NOP instruction only has one addressing method. The implied addressing method is used. The datasheet helps shed light on this addressing method.

![alt text](https://github.com/mxazfar/6502-Computer/blob/main/Implied%20addressing.png?raw=true)

This tells us that the implied addressing method takes in just the opcode and no other inputs. The addressing mode table can give us some insight as to why the instruction takes two clock cycles.

![alt text](https://github.com/mxazfar/6502-Computer/blob/main/Addressing%20Mode%20Table.png?raw=true)

Looking at the instruction time in memory cycles, we can see that the implied addressing takes two clock cycles. This can dispel all concerns regarding errors. 

The hardware configuration at this point can be seen in the schematic below. For ease of reading, the makeshift logic analyzer was left out of the drawing. 

![](https://github.com/mxazfar/6502-Computer/blob/main/Initial%20hardware%20configuration.png)

This approach of hard coding the data values using resistors worked to certify that my hardware setup up to this point was correct. My next goal was to get some human-readable output from the machine. 

## Introducing A ROM

I needed a place to store more complex code. This is where the ROM came into play.

Before I could use assembly language, I decided to use python to create a binary image containing the code I needed. The code for the script can be seen below.

```python
rom = bytearray([0xea] * 32768)

with open("rom.bin", "w") as out_file:
    out_file.write(rom);
```

The pinout of the EEPROM can be seen below.

![alt text](https://github.com/mxazfar/6502-Computer/blob/main/AT28C256%20Pinout.png?raw=true)

After connecting power and ground, I connected the data bus and address bus of the MPU to the busses on the EEPROM. I also decided to tie the Write Enable pin high, as I wasn't going to write to the ROM while it was in the computer at any point. The Output Enable and Chip Select pins were tied low to ensure that the EEPROM was always outputting its contents.

Connecting power to the computer, I was surprised to see processor acting unpredictably yet again. This wasn't entirely unsuspected. The chip enable pin on the EEPROM was not tied to anything, so it was not outputting anything. After tying the pin low, the processor worked exactly as expected for all addresses that were less than 0x8000. This made sense because the EEPROM is 32KB, which would contain addresses 0x0000 through 0x7FFF.

While this worked to get the MPU to do nothing, this was not a long term solution. I had not considered the reset pin of the MPU at all; it had been tied high in the initial hardware setup, so the processor just started from a random spot whenever it was turned on. The datasheet can give us some information on the reset pin. 

>The Reset (RESB) input is used to initialize the microprocessor and start program execution. The RESB signal must be held low for at least two clock cycles after VDD reaches operating voltage. Ready (RDY) has no effect while RESB is being held low. All Registers are initialized by software except the Decimal and Interrupt disable mode select bits of the Processor Status Register (P) are initialized by hardware. When a positive edge is detected, there will be a reset sequence lasting seven clock cycles. The program counter is loaded with the reset vector from locations FFFC (low byte) and FFFD (high byte). This is the start location for program control. RESB should be held high after reset for normal operation.

The first thing I took from this was that I needed to include the addresses 0xFFFC and 0xFFFD in my EEPROM's range so that it could tell the processor where the reset vector is pointing. This was as simple as inverting and connecting the 16th address pin of the MPU to the chip select pin on the EEPROM. The 74LS04 IC was used to invert the signal (datasheet can be found [here](https://www.ti.com/lit/ds/symlink/sn74ls04.pdf)). This resulted in the EEPROM being active only when the 6502 was reading from addresses 0x8000 and 0xFFFF. In return, this satisfied our requirement of including the reset vector in the ROM. I also decided to hook up a button to the RESB pin on the processor so I could toggle resets. 

My code for filling the EEPROM had to be edited to add the reset vector. I needed to specify the reset vector as 0x8000 to ensure that the processor doesn't leave the range of the EEPROM. The processor is little endian, meaning it takes in the lower byte of the address first and the higher byte second. I had to store these at what the processor would view as 0xFFFC and 0xFFFD. Since the entire address space was shifted up, I had to write these values to 0x7FFC and 0x7FFD in the EEPROM. The python code below does a better job of explaining. 

```python
rom = bytearray([0xea] * 32768)

rom[0x7ffc] = 0x00
rom[0x7ffd] = 0x80

with open("rom.bin", "w") as out_file:
    out_file.write(rom);
```

After writing this to the EEPROM and powering up the computer, the output behaved as expected after the reset button was pushed. This told me that the processor is able to retrieve the location of the reset vector from the ROM correctly, ensuring that the ROM had been set up correctly.

The hardware configuration with the ROM set up can be seen below. 

![](https://github.com/mxazfar/6502-Computer/blob/main/Hardware%20configuration%20with%20EEPROM.png)

## Blinking Some LEDs


With the ROM set up, I wanted to produce some output that I could actually see and read. I considered wiring the data lines to LEDs and try to make some predictable output, but I quickly realized this wouldn't work. The data bus puts whatever it's reading or writing on the lines, meaning I would be seeing the instructions on the LEDs as well. I needed to bring the Virtual Interface Adapter into play. 

The pinout for the 65c22 VIA can be seen below. 

![](https://github.com/mxazfar/6502-Computer/blob/main/W65C22%20Pinout.png)

At first, the pinout seems overwhelming--there's a lot going on here and a lot of pins to consider. Right off the bat, the PAx and PBx series of pins can be evaluated in context to be the data register pins. These are connected to shift registers internally that store data that is sent to the IC. The CBx and CAx series of pins are used for interfacing with peripheral devices such as buttons and switches. Like the 6502, the Dx pins are used for data.

I was only concerned with the chip select, data, and clock pins. In order to talk to the VIA, I needed to make sure that all of the chip select pins were set. There are two on this chip; CS1, which is active high, and CS2B, which is active low. I needed to find some address space in my computer that I could allocate to this I/O handling. 

![](https://github.com/mxazfar/6502-Computer/blob/main/65C22%20Memory%20Map.png)

The memory map for the VIA can be seen above. This tells us that the RS3-RS0 pins are used to select which internal register we're talking to. Also, the write/read indication in the table tells us that the RWB signal from the processor has to be connected to the RWB pin of this chip. 

Addresses 0x8000 and 0xFFFF were reserved for the ROM, so I had the lower half of the address space to work with here. I needed to have a sizable portion of the address space to save for the RAM, and I also didn't want to add any more hardware than I needed to. Conveniently, I already had the inverted output of A15 from the processor, so I wired this to CS2B. Then, I wired A14 directly to CS1. This made it so the VIA's address space spanned from 0x4000 to 0x7FFF. This was WAY more space than I needed, but it worked for the time being. 

I decided to tie the first four address pins on the processor to the four register select pins on the VIA. This made it so addresses 0x4000-0x400F were the actual functional addresses for the VIA.