<p align="center">
  <img src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_LOGO_small.jpg" alt="Logo" width="150">
</p>   

<h1 align="center">
  ICY40 functional blocks
</h1>

## Overview

The following picture shows the empty FPGA and the board components attached to it. Please note that the diagram is very simplified.

On the left side of the FPGA there is a 20MHz oscillator that can provide a clock to your synchronous logic designs.

Below there is a 3.3V only [PMOD connector](https://en.wikipedia.org/wiki/Pmod_Interface) similar to Type 1A (extended GPIO). Its eight signals are directly connected to the FPGA and can be freely used as inputs, outputs or bidirectional signals to attach external hardware modules.

On the FPGAs right side at the bottom there are five push buttons, labeled PB0..PB4 on the board. They are directly attached to the FPGA, debounced and read as logic 1 when pressed and as logic 0 when released.

Above there are five LEDs, labeled L0..L4 on the board. They are also directly attached to the FPGA, on at logic 1 and off at logic 0.  
There is also a RGB LED, each color driven by a dedicated FPGA pin, with logic 1 being on an logic 0 being off.

Right above it is a block named 'drivers and shift regs' that is attached to an 8-fold DIP-switch and a 4-digit 7-segment display. The FPGA has not enough pins to attach these devices directly, therefor they are connected via a simple serial bus and some shift registers. The displays digits are multiplexed and require some logic anyhow.

The first four functional blocks (oscillator, PMOD, push buttons and LEDs) are ideally suited for beginners experiments and the introduction to digital logic design in VHDL (or Verilog). If a certain skill level is reached, it is possible to interface and use the DIP-switches and the 7-segment display.

The remaining components are rather suited to be used with a microprocessor like the EC16, that can be instantiated in the FPGAs logic.

Channel B of the FT2232H (USB 2.0 Hi-Speed to UART/FIFO converter) can serve as COM-Port to an attached host computer, while channel A is the programming interface to load the FPGAs logic design into the 'CONF FLASH'.


<p align="center">
  <img src="https://github.com/Edgar-Conzen/ICY40/blob/main/Doc/ICY40_FPGA_empty.jpg" alt="ICY40 FPGA empty">
</p>   


