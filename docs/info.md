## How it works

The design measures the **duty cycle of a PWM signal** on `ui[0]` and shows it as large text on a **VGA monitor** (640×480 @ 60 Hz), for example `37.5%`.

![VGA output for a 37.5 % PWM input (from simulation)](vga_frame.png)

The design has three parts:

1. **Input synchroniser.** `ui[0]` goes through a 3-flip-flop synchroniser. A rising edge is detected when the signal changes from 0 to 1.
2. **Measurement and division.** On a rising edge, two counters start. One counts the whole period and the other counts only the cycles where the input is high. On the next rising edge, the design divides `high / period` by long division in base 10. It repeats "×10, then subtract the period until the remainder is smaller" three times, which gives the tens, ones and tenths digits. The result is truncated to 0.1 %.
3. **VGA generator.** Standard 640×480 timing (800×525 total, negative sync pulses). The 6 characters come from a built-in 5×7 font scaled ×8, so each character cell is 64×64 px. The text is yellow on a dark blue background.

If no edge arrives for 32 767 clock cycles (about 1.3 ms), the input is treated as constant. The display then shows `0.0%` (input low) or `100.0%` (input high).

A new reading is produced every two PWM periods, so about 500 times per second for a 1 kHz input.

### Limits

| Item | Value |
|---|---|
| Clock | 25.175 MHz (25 MHz also works) |
| Lowest PWM frequency | ~770 Hz (period must be shorter than ~1.3 ms) |
| Highest tested frequency | 100 kHz (tested on an FPGA) |
| Full 0.1 % accuracy | up to ~25 kHz (needs ≥ 1000 clock cycles per period) |
| Display range | 0.0 % – 100.0 % |

Above ~25 kHz the meter still works, but one PWM period has fewer clock cycles, so each reading step is bigger than 0.1 %. Step size ≈ PWM frequency ÷ clock frequency. At 100 kHz that is ~0.4 %, because one period is only ~252 clock cycles.

## How to test

1. Connect a [Tiny VGA PMOD](https://github.com/mole99/tiny-vga) to the output PMOD (`uo[7:0]`) and plug in a VGA monitor.
2. Set the clock to 25.175 MHz (or 25 MHz).
3. Reset the design: hold `rst_n` low for a few cycles, then release it.
4. Feed a PWM signal of about 1 kHz into `ui[0]`. It can come from a function generator, a microcontroller, or the RP2040 on the Tiny Tapeout demo board.
5. Change the duty cycle. The number on the screen should follow it.

Without a signal the screen shows `0.0%`. With `ui[0]` tied high it shows `100.0%`.

## External hardware

- Tiny VGA PMOD + VGA monitor
- A PWM signal source (function generator, microcontroller, or the demo board's RP2040)
