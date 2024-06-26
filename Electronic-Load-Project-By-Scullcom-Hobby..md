## Part 1:-

Explain about:-
1. Function of MOSFET.
2. Block Diagram of Electronic load.
3. Schematics.

Components Used:-
1. AD8630 op amp.
2. MPC4725 12-bit DAC.
3. MCP3426 16 bit ADC.
4. STP26nm60n MOSFET.

For [Source Code](../blob/main/extra/src/Part1.ino).

![BlockDiagram](https://github.com/YashJ619/Electronic-Load/assets/48347449/ca7604cb-6f77-4bc7-9f21-06dc075fadf1)

![Part1SCH](https://github.com/YashJ619/Electronic-Load/assets/48347449/25585e4b-1355-41c3-ac9d-a8a16496e1d5)

***

## Part 2:-

Modifications:-
1. Software upgrades.
2. Added Lipo Battery Discharge feature.
3. Added RTC Chip.
4. Changed Power MOSFET. (To BUK956R1-100E)

Explain about:-
1. Safe Operating area in datasheet.
2. Total Power Dissipation wrt temperature.
3. Temperature rise calculation.

Components Used:-
1. BUK956R1-100E Logic Level MOSFET.
2. MCP79410 RTC IC.

For [Source Code](../blob/main/extra/src/Part2.ino).

***

## Part 3:-

Modifications:-
1. Replaced Buttons with keypad.
2. Added Voltage Ref IC for DAC.
3. Added Protection for op amp.
4. Software upgrades.
5. Improved Current Reading.
6. Zero reading with No Load.

Explain about:-
1. Requirement of voltage ref ic and how to improves accuracy.
2. How adding a resistor in input can protect op amp if mosfet is shorted.

Components Used:-
1. UF5408 Diode across current sense resistor.
2. MCP79410 RTC IC.
3. REF5040 Voltage Ref IC. (Capacitors with low esr are better so tantalum capacitors are used)

For [Source Code](../blob/main/extra/src/Part3.ino).
For [Schematics](../blob/main/extra/DC_Load_Schematic_ver3.pdf).

***

## Part 4:-

Modifications:-
1. Load Voltage Sense circuit.
2. Adding parallel MOSFET.

Explain about:-
1. Requirement of voltage ref ic and how to improves accuracy.
2. How adding a resistor in input can protect op amp if mosfet is shorted.

Components Used:-
1. UF5408 Diode across current sense resistor.
2. MCP79410 RTC IC.
3. REF5040 Voltage Ref IC. (Capacitors with low esr are better so tantalum capacitors are used)

For [Source Code](../blob/main/extra/src/Part4.ino).
For [Schematics](../blob/main/extra/DC_Load_Schematic_ver4.pdf).

***

## Part 5:-

Modifications:-
1. Improvements to parallel MOSFET.
2. User defined battery cut off voltage.
3. User defined safety limits.
4. Transient mode option.
5. Software bug fix and upgrade.

Explain about:-
1. Alternative MOSFET. (STP80NF55, PSMN2R5-60PL, IRL3705NPbF)
2. How there is mismatch of current in Parallel MOSFETs. How that could be improved.
3. Explains how gate voltage is related to temperature of MOSFET. How to compensate it with temperature. 
4. On resistance factor vs junction temperature. (mostly it is positive temperature coefficient PTC)
5. Transient modes like continuous, toggle, pulse.

For [Source Code](../blob/main/extra/src/Part5.ino).
For [Schematics](../blob/main/extra/DC_Load_Schematic_ver5.pdf).
