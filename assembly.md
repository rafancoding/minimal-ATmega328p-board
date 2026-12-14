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

  To program it use a AVY-ISP programmer\
  It's kinda like a USB

   
  
