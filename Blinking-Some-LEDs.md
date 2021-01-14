With the ROM set up, I wanted to produce some output that I could actually see and read. I considered wiring the data lines to LEDs and try to make some predictable output, but I quickly realized this wouldn't work. The data bus puts whatever it's reading or writing on the lines, meaning I would be seeing the instructions on the LEDs as well. I needed to bring the Virtual Interface Adapter into play. 

The pinout for the 65c22 VIA can be seen below. 

![](https://github.com/mxazfar/6502-Computer/blob/main/W65C22%20Pinout.png)

At first, the pinout seems overwhelming--there's a lot going on here and a lot of pins to consider. Right off the bat, the PAx and PBx series of pins can be evaluated in context to be the data register pins. These are connected to shift registers internally that store data that is sent to the IC. The CBx and CAx series of pins are used for interfacing with peripheral devices such as buttons and switches. Like the 6502, the Dx pins are used for data.

I was only concerned with the chip select, data, and clock pins. The PHI2 signal from the processor could be fed directly into the PHI2 signal for the VIA. In order to talk to the VIA, I needed to make sure that all of the chip select pins were set. There are two on this chip; CS1, which is active high, and CS2B, which is active low. I needed to find some address space in my computer that I could allocate to this I/O handling. 

![](https://github.com/mxazfar/6502-Computer/blob/main/65C22%20Memory%20Map.png)

The memory map for the VIA can be seen above. This tells us that the RS3-RS0 pins are used to select which internal register we're talking to. Also, the write/read indication in the table tells us that the RWB signal from the processor has to be connected to the RWB pin of this chip. 

Addresses 0x8000 and 0xFFFF were reserved for the ROM, so I had the lower half of the address space to work with here. I needed to have a sizable portion of the address space to save for the RAM, and I also didn't want to add any more hardware than I needed to. Conveniently, I already had the inverted output of A15 from the processor, so I wired this to CS2B. Then, I wired A14 directly to CS1. This made it so the VIA's address space spanned from 0x4000 to 0x7FFF. This was WAY more space than I needed, but it worked for the time being. 

I decided to tie the first four address pins on the processor to the four register select pins on the VIA. This made it so addresses 0x4000-0x400F were the actual functional addresses for the VIA. To read the outputs, I wired some LEDs from PB7-PB0 to ground. This would tell me what was on Port A of the VIA.

With this set, I was ready to start working in assembly to blink some LEDs. In order to make the code readable by the microprocessor, I needed an assembler that would convert my code into machine code. I decided to use [vasm](http://sun.hasenbraten.de/vasm/), the same assembler that Ben used. I would write all of my code in Xcode and then call the assembler from the terminal to do its work. This particular assembler is capable of producing a binary image that I can write to my ROM, which makes life a lot easier. 

The code below is used to blink 8 LEDs in an alternating pattern. 

```assembly
  lda #$ff ; Initialize Data Direction Register B as output
  sta $4002

  lda #$ff ; Initialize Data Direction Register A as output
  sta $4003

loop:

  lda #$AA ; Output 0xAA on Port A
  sta $4000

  lda #$55 ; Output 0x55 on Port A
  sta $4000

  jmp loop
```

The actual steps to assemble this code through the terminal/command prompt can be found in the Vasm documentation. 

Both of the Data Direction registers were set to output; this ensured that the data being sent to the VIA was being output. The actual output code just sent the data that needed to be output to Port B using its address. In my actual code, I set labels for the DDRA/B and PORTA/B, as it is used very often and working with labels is a lot easier than remembering the exact addresses. The jump instruction is used to constantly blink the lights. This creates an infinite loop, with the lights alternating. 

At this point in the project, the hardware was getting closer and closer to taking its final shape. The schematic below shows the configuration up to this point. 

![](https://github.com/mxazfar/6502-Computer/blob/main/Hardware%20configuration%20with%20VIA.png)