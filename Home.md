[<img src="https://raw.githubusercontent.com/viktor-nikolov/MicroZed-carrier-board/cbc53ab833aa328aa3051364141493cb9c02e633/pictures/Carrier_board_with_MicroZed.jpg" title="" alt="" width="142">](https://github.com/viktor-nikolov/MicroZed-carrier-board/blob/cbc53ab833aa328aa3051364141493cb9c02e633/pictures/Carrier_board_with_MicroZed.jpg)  [<img src="https://raw.githubusercontent.com/viktor-nikolov/MicroZed-carrier-board/cbc53ab833aa328aa3051364141493cb9c02e633/pictures/Carrier_board_detail.jpg" title="" alt="" width="142">](https://github.com/viktor-nikolov/MicroZed-carrier-board/blob/main/pictures/Carrier_board_detail.jpg)

# List of the carrier board features

- 106 digital I/O pins exposed via female headers.
  
  - 16 I/O pins work on 5 V (exposed via two PMOD headers), rest of the pins work on 3.3 V

- 2 analog input pins XADC VP/VN

- 2 LEDs

- 2 push buttons

- 50 MHz precision oscillator (intended as an external clock input to the FPGA Programmable Logic)

- UART to USB on-board conversion chip with the micro-USB connector (intended to enable UART communication for the FPGA Programmable Logic)

- Power input via micro-USB connector or via screw terminal. On board power switch.

- Compatible with both [MicroZed 7010](https://www.avnet.com/shop/us/products/avnet-engineering-services/aes-z7mb-7z010-som-g-rev-h-3074457345644698173/?INTCMP=AMER-ECOMM-AVNET-BOARDS-AVT-INT-WEB-MICROZED-PRODUCTS-08282021) and [MicroZed 7020](https://www.avnet.com/shop/us/products/avnet-engineering-services/aes-z7mb-7z020-som-g-rev-h-3074457345644698177/?INTCMP=AMER-ECOMM-AVNET-BOARDS-AVT-INT-WEB-MICROZED-PRODUCTS-08282021).

# How to use

## Powering the board

The default way to power the board is micro-USB connector CON1, which doesn't have any other function but 5V power supply. Connecting power to CON1 (or terminal J1) is mandatory for the board to operate.

When also micro-USB connector on the MicroZed is connected to a computer, both micro-USB connectors contribute to the current delivery for both MicroZed and the board.

I put a power switch on the board.
When the board is connected to the power and the switch is in off position, PWR_ENABLE signal of MicroZed is driven low and the MicroZed is shut down.

Alternatively the board can be powered from a lab power supply via screw terminal J1. J1 is meant to be soldered DIY, production files don't contain it.

> **<code style="color : red">WARNING</code>**
> There is no polarity protection on the terminal J1. I didn't want a voltage drop of protective diode.
> 
> In the case of wrong polarity components on the board will be damaged but the MicroZed will be safe. The MicroZed has a protective Schottky diode D9 on the 5 V input. 

## Pinout

### Digital I/O pins

### LEDs and switches

### 50 GHz oscillator

## UART to USB

### Power and ground headers