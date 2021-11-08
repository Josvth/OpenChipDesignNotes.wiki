# Tim Ansell - Keynote
Slack space: join.skywater.tools

Sky130nm

Planning a 90nm and 65nm node

# Tom Spyrou & Matt Liberty - OpenROAD update

- Schedule barrier: RTL-to-GDS in 24 hours
- Expertise barrier: No-human-in-the-loop, tapeout GDS
- Cost barrier: Open source

Openroad V2.0:
- Input: Verilog + libraries, constraints
- Logic Synthesis
- Floorplanning
- Placement
- Clock & Optimization
- Global and Detailed Routing
- Layout Finishing
- GDSII final layout

Initally focused on Logic synthesis, placement clock tree, timing optimization. -> Denser and faster

Supporting GF12, Intel22, GF55, TSMC65, SKY90, SKY130

Show clock trees

**Demo of openROAD**
- Congestion Map display (desity of routing used)
- Example chip shows a lot of congestion around the "modules"
- Really looks like an auto-router uglyness. But if it works it works
- Can show timing paths ??Setup & Hold paths??
- Allow to create own buttons

Klayout -> works in the GDS world (no nets/connectivity)

# David Hulton - Fault Injection: Attacks and Defenses

Glitching/Fault injection & prevention presentation
Attacks:
- EMFI
- BBI - Body bias injection
- Laser

Mitigations:
- hardware detectors

David implemented an glitch detector based on clock and data line inconsistencies

# Lucas Klemmer - Programmable Waveform Analysis using WAL

Waveform vierwer has too much information when debugging a chip.

WAL: Waveform Analysis Language
Implemented in Python

Complicated language to read imo. How about loading the data into a python struct?

# Joe Fritz - 101 ways to flip your bits and 100 ways to prevent it
_Not really my thing_

