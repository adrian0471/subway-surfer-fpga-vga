# Subway Surfer FPGA VGA Game

**UC Santa Cruz · Logic Design**  
Verilog · Basys 3 FPGA · VGA · Simulation and waveform analysis

Built a game inspired by Subway Surfers in Verilog on a Basys 3 FPGA. The player moves left or right to avoid trains while an on-screen bar tracks energy.

## Design overview

![FPGA game diagram showing controls, state machines, collision logic and display](design.svg)

This functional diagram groups the parts of the design by behavior.

- **Input and movement.** Synchronized pushbutton inputs and used a finite state machine to control player movement.
- **Train motion.** Updated multiple object positions independently of the player.
- **Collision and energy.** Compared player and train positions and tracked state for the energy bar.
- **Video.** Displayed the player, obstacles and energy on a VGA monitor.

## Verification

Wrote simulation testbenches, inspected waveforms and debugged the design on the FPGA.

| Test case to repeat | Expected behavior |
| --- | --- |
| Request a move at the outer lane | Player remains within the allowed lanes |
| Place a train in the next lane at the same height | No collision |
| Overlap the player and a train in the same lane | Collision logic responds according to the game rules |
| Inspect the last pixel and last line | Counters wrap at the selected VGA timing boundaries |

## Hardware and build

A Basys 3 board drives a VGA monitor. The left and right buttons control the player. Rebuilding requires the original Verilog modules, testbenches and matching XDC pin assignments.
