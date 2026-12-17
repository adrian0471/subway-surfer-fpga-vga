# Verilog sources

Keep the original relative paths or document any changes to the Vivado project. Organize files by purpose once the final build is available.

| Path | Contents |
| --- | --- |
| rtl/ | Synthesizable Verilog for the top level, controls, object motion, collisions and VGA output |
| sim/ | Testbenches and simulation stimulus |
| constraints/ | XDC file matching the actual top-level ports and clock |

Record the FPGA part, Vivado version, top module, clock frequency and simulation entry points. Check that each testbench runs against the same RTL revision used on the board.
