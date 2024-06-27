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
3. Software upgrade.

Explain about:-
1. Use of differential op amp for voltage sensing for better accuracy.

Components Used:-
1. OPA277 differential op amp. (Through adding inverting supply and differential op amp we can go down to 0v if needed)
2. ICL7660 Inverting voltage converter.
3. REF5040 Voltage Ref IC. (Capacitors with low esr are better so tantalum capacitors are used)

For [Source Code](../blob/main/extra/src/Part4.ino).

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

***

## Part 6:-

Modifications:-
1. Improvements to parallel MOSFET drive circuit.
2. Added External Pulse drive circuit.

Explain about:-
1. How there is still mismatch of current in Parallel MOSFETs. How that could be improved.

Components Used:-
1. 4N25 Opto coupler.
2. 74LVC2G14.

For [Source Code](../blob/main/extra/src/Part6.ino).

![Part6SCH](https://github.com/YashJ619/Electronic-Load/assets/48347449/e87b9ff1-7f45-4aac-8d40-0d8b2eac2c50)

![Part6SCH2](https://github.com/YashJ619/Electronic-Load/assets/48347449/63892079-46d6-4fcb-a440-bf6f3bb62513)

***

## Part 7:-

Modifications:-
1. Input Reverse Voltage Protection with Diode.
2. Output offset voltage error correction in op-amp.
3. Fixed inrush current flow on startup. 
3. Replaced inverting voltage IC with LTC1040.
4. Improvement to gate drive circuit.
5. PWM control FAN.

Explain about:-
1. How offset voltage could be corrected.
2. How inverting voltage regulator could be made more precise.  

Components Used:-
1. MBR41H100CT.
2. LTC1046.

For [Source Code](../blob/main/extra/src/Part7.ino).

![Part7pic1](https://github.com/YashJ619/Electronic-Load/assets/48347449/e5f765f2-bf50-401e-9b20-e645ade70f88)

![Part7pic2](https://github.com/YashJ619/Electronic-Load/assets/48347449/349cd3a7-6cdc-411c-b948-a34125a4a376)

![Part7pic3](https://github.com/YashJ619/Electronic-Load/assets/48347449/d3159000-3880-4605-82cb-1050df0f595b)

![Part7SCH](https://github.com/YashJ619/Electronic-Load/assets/48347449/d38bdb25-7a65-462a-af38-4fa1041b0253)

***
