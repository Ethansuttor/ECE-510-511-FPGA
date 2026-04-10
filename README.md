# FPGA Synchronous Data Pipeline & Display Controller

Vivado project targeting the Artix-7 Basys3 FPGA. Implements a synchronous data pipeline with hardware-level button debouncing via D flip-flop shift register, a binary-to-BCD converter, and a multiplexed 7-segment display driver.

Only 117 of 20,800 available logic slices utilized.

## Source Files

| File | Description |
|------|-------------|
| `top_counter_system.vhd` | Top-level module |
| `bin_to_bcd.vhd` | Binary to BCD converter |
| `debouncer.vhd` | D flip-flop shift register debouncer |
| `ssd_driver.vhd` | Multiplexed 7-segment display driver |
| `ten_bit_counter.vhd` | 10-bit synchronous counter |
| `basys3_project_constraints.xdc` | Pin constraints for Basys3 |

**Course:** ECE 510/511 — Digital Design / FPGA Design, University of Louisville (Spring 2025)
