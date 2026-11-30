![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# PWM to VGA

My Chipathon project for [Tiny Tapeout](https://tinytapeout.com).

It reads a PWM signal and shows its duty cycle on a VGA monitor, for example `37.5%`.

![VGA output](docs/vga_frame.png)

## How to use

- Put a PWM signal into `ui[0]`.
- Connect a Tiny VGA PMOD to the outputs (`uo[7:0]`) and plug in a monitor.
- Clock: 25.175 MHz (25 MHz also works).

## Tested

Tested on an FPGA. It works with PWM up to 100 kHz.

## About

This is my first time working with Verilog and Tiny Tapeout. I wrote most of the code with help from AI.

More details: [docs/info.md](docs/info.md)
