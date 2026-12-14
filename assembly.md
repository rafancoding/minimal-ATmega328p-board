So what do you need to create this?

# Equipment

   This feels like I'm writing a science experiment in school :|
   It would be nice for you to have:

   - soldering iron
   - solder
   - tweezers
   - side cutters
   - multimeter
   - a magnifying glass or telescope
   - solder wick / desoldering equipment
   - ESD-safe work surface (and maybe one of those wrist straps)

   Oh yea, you should also have:

   - KiCad
   - Arduino IDE or another AVR development environment
   - an AVR-ISP programmer

   Refer to the BOM for stuff you need to buy.

# Before Soldering

   Before soldering, check for any manufacturing defects in the bare PCB\
   Then check the KiCad schematic and design for the location and orientation of each part\
   Check the footprints of the component compared to the one in KiCad\
   Confirm the polarity markings for the LED\
   And also confirm everything else like pins for the ATmega chip and CH340C\

# Soldering

   A good order would be...

  1. The capacitors and resistors
  2. The fuse and PRTR5V0U2X
  3. The ATmega chip
  4. The CH340C
  5. The crystal and reset button
  6. The LED
  7. The USB-C connector
  8. All other header components

# After Soldering

  Just check if you did anything wrong or if you soldered anything badly\
  Or if you somehow damaged the PCB already\
  Preferably use a multimeter

  When powering it, check the supply voltage is 5V and that the source of power is stable\
  If the board shows signs of overheating, disconnect the board (immediately!)

  Programming can be done as normal USB-to-Serial programming by just plugging a USB into the connector, and then you'd just upload some firmware\
  On that note check if your OS requires a CH340C driver

  You can also use an AVR-ISP programmer and connect it to the AVR-ISP headers

  If it doesn't power on                       - Check the cable, connector, fuse and power\
  If your computer doesn't detect the board    - Check the connection and CH340C\
  If no serial port appears                    - Check the driver and cable\
  If the firmware won't upload                 - Check if there's a bootloader, or if the port and board settings are correct\
  If the ISP programmer doesn't detect the MCU - Check the ISP wiring, clock config and the power\
  If the LED doesn't work                      - Check the LED polarity, resistors and the circuit\
  If the board starts to overheat              - It has probably short-circuited, so check component orientations and power

   
  
