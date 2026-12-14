The pinout is basically the same as the Arduino R3's pinout.
But if you don't know...

D2 - `GPIO`, `INT0`, `PCINT`\
D3 - `GPIO`, `PWM`, `INT1`, `PCINT`\
D4 - `GPIO`, `PCINT`\
D5 - `GPIO`, `PWM`, `PCINT`\
D6 - `GPIO`, `PWM`, `AIN0`, `PCINT`\
D7 - `GPIO`, `AIN1`, `PCINT`\
D8 - `GPIO`, `ICP1`, `PCINT`\
D9 - `GPIO`, `PWM`, `PCINT`\
D10 - `GPIO`, `PWM`, `SS`, `PCINT`\
D11 - `GPIO`, `PWM`, `MOSI`, `PCINT`\
D12 - `GPIO`, `MISO`, `PCINT`\
D13 - `GPIO`, `SCK`, `PCINT`

A0 - `ANALOG`, `PCINT`\
A1 - `ANALOG`, `PCINT`\
A2 - `ANALOG`, `PCINT`\
A3 - `ANALOG`, `PCINT`\
A4 - `ANALOG`, `SDA`, `PCINT`\
A5 - `ANALOG`, `SCL`, `PCINT`

This PCB doesn't have TX or RX, but it's all good since we don't need them.

Don't forget the AVR ISP :)

1 - `MISO`\
2 - `+5V`\
3 - `SCK`\
4 - `MOSI`\
5 - `RESET`\
6 - `GND`
