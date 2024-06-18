**Basic Implementation** from EEVblog. [Video](https://www.youtube.com/watch?v=8xX2SVcItOA&t=868s&ab_channel=EEVblog)
  Shows a very basic circuit and components need to make a electronic load.
  Teaches about thermal design and heat sink calculations.  
  
Components Used:-
  1. MOSFET MTP3055. (Logic Level MOSFET) 
  2. LM324. (Good to use a Precision op-amp or rail to rail op-amp)

![Basic CKT](https://github.com/YashJ619/Electronic-Load/assets/48347449/3799d0d5-37f2-44f9-bd9c-5a2e2723f657)![Battery Loging CKT](https://github.com/YashJ619/Electronic-Load/assets/48347449/f7f09214-7e58-4164-94b3-1ab575a8aa4d)

***

**Basic Implementation from Electronoobs (Analog version)** [Video](https://www.youtube.com/watch?v=88xuhR30-dY&ab_channel=Electronoobs).
He has pretty much followed the same circuit in EEVblog. Directly Driving the MOSFET from op amp. For [Source Code](../blob/main/extra/src/analog_ctrl_el.ino).

Components Used:-
1. MOSFET IRL3103.
2. LM324 op-amp.
3. ADS1115 ADC 16-bit.

![sch_1](https://github.com/YashJ619/Electronic-Load/assets/48347449/9ab1b49e-9fa5-4a15-afee-2af54fb37f8c)

***

**Upgraded Version to digitally control the MOSFET by Electronoobs**. [Video](https://www.youtube.com/watch?v=3XEf05flC4Q&ab_channel=Electronoobs)
Here he uses 12-bit DAC to precisely control the op amp  non inverting input voltage. For [Source Code](../blob/main/extra/src/digital_ctrl_el.ino).

Components Used:-
1. IRF3205.
2. MCP4725 12-bit DAC.

![sch_1 (1)](https://github.com/YashJ619/Electronic-Load/assets/48347449/52271b07-f3cc-40df-a4fb-b3f9036ecb09)

***

**Video from theBreadboard. Explain need of external components in feedback loop with op amp to drive MOSFET.** [Video](https://www.youtube.com/watch?v=vd5IBFFjnOc&t=1983s&ab_channel=theBreadboard)

Very nice explanation of problems in driving MOSFET.
Components Used:-
1. TLC2142 op amp.
2. IFRP640.

***

**Video from theBreadboard. Improvements made by him in old design.**  [Video](https://www.youtube.com/watch?v=rh32ylmlz-A&ab_channel=theBreadboard)

Change gate drive resistor, added capacitor in parallel to gate drive resistor, change value of feedback resistor.