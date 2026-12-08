# Asynchronous FIFO (Verilog)

An 8-deep, 8-bit asynchronous FIFO written in Verilog, with independent write and read clocks. Simulated in Vivado.

## Features
- Separate write clock (`wclk`) and read clock (`rclk`)
- Depth 8, data width 8 bits
- 4-bit pointers (extra MSB) to distinguish full from empty
- Two-flop synchronizers for pointers crossing clock domains
- `full` and `empty` flags with overflow/underflow protection
- Active-high asynchronous reset

## Ports

| Port    | Dir    | Width | Description               |
|---------|--------|-------|---------------------------|
| `wclk`  | Input  | 1     | Write clock               |
| `rclk`  | Input  | 1     | Read clock                |
| `rst`   | Input  | 1     | Asynchronous reset (high) |
| `wen`   | Input  | 1     | Write enable              |
| `ren`   | Input  | 1     | Read enable               |
| `din`   | Input  | 8     | Write data                |
| `dout`  | Output | 8     | Read data                 |
| `full`  | Output | 1     | FIFO full flag            |
| `empty` | Output | 1     | FIFO empty flag           |

## How It Works
- **Write:** when `wen=1` and the FIFO is not full, `din` is stored at `mem[wptr]` and `wptr` increments.
- **Read:** when `ren=1` and the FIFO is not empty, `mem[rptr]` is sent to `dout` and `rptr` increments.
- **Full:** the MSBs of `wptr` and the synchronized `rptr` differ, and the lower 3 bits are equal.
- **Empty:** the synchronized `wptr` equals `rptr`.
- **Synchronizers:** `wptr` is passed through two flip-flops (`w1`, `w2`) into the read clock domain, and `rptr` through two flip-flops (`r1`, `r2`) into the write clock domain.

## Files
- `asyn_fifo.v` – Design (RTL)
- `asyn_fifo_tb.v` – Testbench
- `asyn_fifo_waveform.png` – Simulation waveform

## Simulation
- `wclk` period = 10 ns, `rclk` period = 14 ns
- 9 write attempts are made with random data
- The first 8 writes are stored and `full` asserts, so the 9th write is rejected
- With `ren=1`, data is read back in the same order it was written (first in, first out)
- `empty` asserts once all stored data has been read

![Simulation waveform](asyn_fifo_waveform.png)

## How to Run
1. Open Vivado and create a new project.
2. Add `asyn_fifo.v` as a design source and `asyn_fifo_tb.v` as a simulation source.
3. Run **Behavioral Simulation** and view the waveform.

## Future Improvements
- Use Gray-coded pointers for safer clock domain crossing
- Reset `dout` to avoid `xx` before the first read
- Add almost-full / almost-empty flags
- Make depth and width parameters

## Tools
- Verilog HDL
- Xilinx Vivado

## Author
**KOLLI PREM**
[KOLLIPREM14](https://github.com/KOLLIPREM14)
