# FPGA VGA runner

**UC Santa Cruz · Logic Design**  
Verilog · Basys 3 FPGA · VGA · Simulation and waveform analysis

I built a lane-switching arcade game inspired by Subway Surfers. The player moves left or right to avoid moving trains while the display tracks energy. My focus was making the controller, moving objects and display agree on each game update.

[Source layout](src/) · [Gameplay and verification captures](media/)

## Design overview

```mermaid
flowchart TD
  B[Left and right buttons] --> S[Input synchronization]
  S --> P[Player lane]
  T[Train positions] --> C[Collision logic]
  P --> C
  C --> E[Energy state]
  E --> V[VGA output]
  P --> V
  T --> V
```

This functional diagram groups the parts of the design by behavior.

- **Input and movement.** I synchronized pushbutton inputs and used a finite state machine to control player movement.
- **Train motion.** I updated multiple object positions independently of the player.
- **Collision and energy.** I compared player and train positions and tracked state for the energy bar.
- **Video.** I displayed the player, obstacles and energy on a VGA monitor.

## How I checked it

I wrote simulation testbenches, inspected waveforms and debugged the design on the FPGA. For a movement bug, I want to see the raw button, synchronized input, movement update and player state on the same time axis. The first point where they disagree narrows the search.

| Test case to repeat | Expected behavior |
| --- | --- |
| Request a move at the outer lane | Player remains within the allowed lanes |
| Place a train in the next lane at the same height | No collision |
| Overlap the player and a train in the same lane | Collision logic responds according to the game rules |
| Inspect the last pixel and last line | Counters wrap at the selected VGA timing boundaries |

## Hardware and build

A Basys 3 board drives a VGA monitor. The left and right buttons control the player. Rebuilding requires the original Verilog modules, testbenches and matching XDC pin assignments. This review copy documents the design while those files and the gameplay recording are being collected.

This is an independent student project. No commercial game assets are included.
