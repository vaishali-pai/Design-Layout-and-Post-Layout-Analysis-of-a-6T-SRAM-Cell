This project covers the design and physical implementation of a 6-transistor SRAM cell using 45nm GPDK technology at a supply voltage of 1 V. The cell uses two cross-coupled CMOS inverters to store one bit of data and two access transistors controlled by the word line to perform read and write operations.

The workflow includes transistor sizing, schematic design, testbench creation, and pre-layout simulation to verify read and write functionality. The physical layout was created using Cadence Virtuoso Layout XL and verified through DRC and LVS checks. Parasitic resistance and capacitance were extracted using Quantus QRC for post-layout simulation.

Pre-layout and post-layout results were compared to study the effect of interconnect parasitics on power consumption and timing. Static Noise Margin (SNM) analysis was also performed to evaluate the cell’s hold and read stability.
