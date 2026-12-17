# VGA runner verification plan

[Project overview](README.md)

I used simulation and board-level debugging during development. This is a checklist for a repeatable verification pass. Record actual module names, timings and results alongside the matching source revision.

| Test | Stimulus | What to inspect |
| --- | --- | --- |
| Reset | Assert reset during movement, then release it | Player position, train positions and energy return to their specified starting states. |
| Input synchronization | Vary button timing around a clock edge | Only the synchronized control reaches the player state machine. Check the synchronizer structure in the RTL too. |
| Lane limits | Request a move out of bounds at each edge | The player stays within the allowed lanes. |
| Independent motion | Advance multiple trains with the player stationary | Each position updates at the intended enable. |
| Near miss | Align vertical positions in different lanes | No collision is reported. |
| Collision | Place a train and player in the same lane and overlap their visible regions | The collision signal and energy state agree with the game rules. |
| Display timing | Inspect a line boundary and a frame boundary | Pixel and line counters wrap correctly. Compare sync pulses and active video with the selected VGA mode. |

## Evidence to save

- One waveform showing a button press, the synchronized event and a lane change.
- A near miss and a collision captured at comparable positions.
- A short board video showing the player's hand and the display in one continuous shot.
- A Vivado timing summary for the exact constraints and build being demonstrated.

Simulation can check functional timing relationships. Use the implemented design's timing report to assess timing closure.

| Revision | Test | Expected | Observed | Evidence | Result |
| --- | --- | --- | --- | --- | --- |
| | | | | | |
