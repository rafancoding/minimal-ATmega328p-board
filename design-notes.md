Just for clarification...

1 - "Why would you make this?"

  &emsp;There aren't a lot of boards that are decently small, and aren't a copy of the ESP32-C3\
  &emsp;I just wanted one for me :)

2 - "What do the components do?"

  &emsp;I wonder if anyone would actually ask this question... anyways:

  - An ATmega328P-AU is simple and really compatible with the Arduino-based development (since it's literally used in Arduino boards)
  - The CH340C provides USB-to-Serial communication, which is important since I use a USB-C receptacle
  - The USB ESD protection (four legged thing) is a diode that prevents bad things from happening to the board
  - If all goes to worst at least it has a resettable fuse
  - The crystal (16MHz) works as a clock
  - The board includes a 2x3 AVR ISP header, which allows the board to be programmed with an external AVR programmer
  - There is a RESET button... for resetting
  - There are three 1x6 breakout headers, so 12 digital pins, 6 analog and 6 support PWM

3 - "Why is this bad?"

  &emsp;A normal person can just use an ESP32-C3\
  &emsp;It also might not work as well as a normal Arduino due to placement or manufacturing factors (idk)\
  &emsp;I haven't checked how this would work overtime, and there is a possibility it might melt if it runs for like 2 hours
  

