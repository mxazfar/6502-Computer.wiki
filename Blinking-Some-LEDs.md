With the ROM set up, I wanted to produce some output that I could actually see and read. I considered wiring the data lines to LEDs and try to make some predictable output, but I quickly realized this wouldn't work. The data bus puts whatever it's reading or writing on the lines, meaning I would be seeing the instructions on the LEDs as well. I needed to bring the Virtual Interface Adapter into play. 

The pinout for the 65c22 VIA can be seen below. 

![](https://github.com/mxazfar/6502-Computer/blob/main/W65C22%20Pinout.png)

At first, the pinout seems overwhelming--there's a lot going on here and a lot of pins to consider. Right off the bat, the PAx and PBx series of pins can be evaluated in context to be the data register pins. These are connected to shift registers internally that store data that is sent to the IC. The CBx and CAx series of pins are used for interfacing with peripheral devices such as buttons and switches. Like the 6502, the Dx pins are used for data.

I was only concerned with the chip select, data, and clock pins. In order to talk to the VIA, I needed to make sure that all of the chip select pins were set. There are two on this chip; CS1, which is active high, and CS2B, which is active low. I needed to find some address space in my computer that I could allocate to this I/O handling. 

![](https://github.com/mxazfar/6502-Computer/blob/main/65C22%20Memory%20Map.png)

The memory map for the VIA can be seen above. This tells us that the RS3-RS0 pins are used to select which internal register we're talking to. Also, the write/read indication in the table tells us that the RWB signal from the processor has to be connected to the RWB pin of this chip. 

Addresses 0x8000 and 0xFFFF were reserved for the ROM, so I had the lower half of the address space to work with here. I needed to have a sizable portion of the address space to save for the RAM, and I also didn't want to add any more hardware than I needed to. Conveniently, I already had the inverted output of A15 from the processor, so I wired this to CS2B. Then, I wired A14 directly to CS1. This made it so the VIA's address space spanned from 0x4000 to 0x7FFF. This was WAY more space than I needed, but it worked for the time being. 

I decided to tie the first four address pins on the processor to the four register select pins on the VIA. This made it so addresses 0x4000-0x400F were the actual functional addresses for the VIA.