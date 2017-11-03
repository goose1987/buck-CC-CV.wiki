**Constant current battery charger with MPPT**

![block_diagram](https://github.com/goose1987/buck-CC-CV/blob/master/block_diagram.PNG)

## Functional Requirements
* Max input = 160V
* Min input = 45V
* Max output = 33V
* Min output = 25V
* Max output power= 300W
* Target efficiency = 94%
* Output current regulation = +/- 10%
* Power point tracking efficiency = 80%

Design currently does not have an input filter

Schematic : https://github.com/goose1987/buck-CC-CV/blob/master/board/buck_160_28_300_sch.pdf

# Key Design Areas
## Switching frequency

GaN have very small surface area to dissipate heat. In addition, for high voltage step down in a buck, switching losses dominate. Goal is to operate at the highest frequency for the smallest passives. Max switching frequency is bound by max allowable loss of the high side FET

![high side FET loss vs. switching frequency](https://github.com/goose1987/buck-CC-CV/blob/master/trades/hsloss_v_fsw.png)

Comparing 3 200V eGaN devices shows EPC2010C as the best candidate for the application

Fsw max ~= 475 kHz

## Magnetics
Maximize power delivery and minimize core volume. Lands on EQ25LP + PLT, 3C92 for high Bsat. Total volume at ~3600 mm3 

2D analysis using FEMM 

![12A RMS](https://github.com/goose1987/buck-CC-CV/blob/master/FEA/12A_DC.PNG)

![inductance versus current](https://github.com/goose1987/buck-CC-CV/blob/master/FEA/inductance_v_outputcurrent.png)

The core flux line creates current crowding in the windings. Core + plate allows for locating the gap away from the winding to give favorable field orientation. Much better explanation here http://www.ti.com/download/trng/docs/seminar/Topic4LD.pdf 2D illustrations below:

![gap proximity](https://github.com/goose1987/buck-CC-CV/blob/master/FEA/gap_proximity_fx.PNG)

## max power point tracking
Solar array voltages, and the corresponding max power point voltage, are strong function of temperature. Use a small PTC to sense array voltage and add feedforward to the control loop. Converter will regulate input voltage and track power point based on array voltage. This assumes good knowledge of array temperature and pre-characterization of array voltage as a function of temperature. Pretty coarse but simpler than more advanced control like perturb and observe or incremental conductance

![temperature effects on max power point](https://www.researchgate.net/profile/Hussain_Shareef/publication/235761440/figure/fig1/AS:305405709307970@1449825803928/Effects-of-temperature-at-constant-solar-radiation-on-the-PV-module.png)