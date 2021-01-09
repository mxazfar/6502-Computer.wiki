# Designing the Computer

The Western Design Center is the sole producer of the 6502 microprocessor. They also produce other interfacing ICs to help facilitate the I/O functions of the processor using the interrupts located on the processor.

- W65C02S6TPG-14 [Datasheet](https://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf) and [Jameco Link](https://www.jameco.com/z/W65C02S6TPG-14-Western-Design-Center-MPU-8-Bit-14MHz-65KB-Memory-40-Pin-PDIP_2143638.html)  
  This served as the Central Processing Unit (CPU) of the computer. This IC had full control of the computer other than interrupt handling.

- AT28C256 [Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/AT28C256-–-Industrial-Grade-256-Kbit-(32,768-x-8)-Paged-Parallel-EEPROM.pdf) and [Jameco Link](https://www.jameco.com/z/28C256-15-Major-Brands-IC-28C256-15-EEPROM-256K-Bit-CMOS-Parallel_74843.html)   
  This 32KB EEPROM was used to store the contents of the program that would run on the computer. 
  
- HM62256LP-70 [Datasheet](https://www.jameco.com/Jameco/Products/ProdDS/82472.pdf) and [Jameco Link](https://www.jameco.com/z/62256LP-70-Major-Brands-IC-62256LP-CMOS-SRAM-256K-Bit-32Kx8-70ns-Low-Power_82472.html)  
  The Randomly Accessed Memory (RAM) of this computer was stored on this chip. It is essentially the same as the EEPROM, only it is volatile and erases once power is cut off.
  
- W65C22S6TPG-14 [Datasheet](https://www.westerndesigncenter.com/wdc/documentation/w65c22.pdf) and [Jameco Link](https://www.jameco.com/z/W65C22S6TPG-14-Western-Design-Center-Versatile-Interface-Adapter-via-8-Bit-I-O-Ports-14-MHz-40-Pin-PDIP-CMOS-5-Volt_2143591.html)  
  All I/O was handled by this Versatile Interface Adapter (VIA). This included interfacing with the LCD display and handling interrupts.

- 16x2 Character LCD [Datasheet](https://www.jameco.com/Jameco/Products/ProdDS/2160374.pdf) and [Jameco Link](https://www.jameco.com/z/FIT0127-DFRobot-16x2-Character-LCD-Display-White-on-Blue-5V_2160374.html)  
  This display was used to produce human-readable output. It was interfaced to using the VIA. The datasheet for the actual interface adapter on the LCD module can be found [here](https://www.sparkfun.com/datasheets/LCD/HD44780.pdf). 
  
These are not all of the parts that are used. The various modules that are discussed below require their own parts and configurations; the list and datasheets for the parts are included with the documentation of the modules.

As previously stated, this project follows Ben Eater's general 6502 layout closely. Given the nature of 8-bit computing, there really aren't many wildly different hardware configurations. The program essentially has to be stored on an EEPROM given the addressing of the 6502. The selection of the RAM chip is more or less arbitrary, but this specific IC worked well because it's pinout is the exact same as the 28C256. This made the breadboard prototyping stage a lot easier, which was the bulk of the process. The VIA is pretty much essential, as it is designed to work with the microprocessor and presents no timing issues or other complications. The selection of the LCD has some leeway, as it is purely arbitrary and solely used for human-readable output; if that isn't required, then the LCD module is pointless and can be removed. 