## Optimization through iteration

iterate over discrete core geometry and material to optimize loss based on desired max output current. Increase winding results in lower flux swings but higher DC loss. AC winding losses are dependent on geometry and are accounted for later in finite element modeling.

Automated using matlab scripts : https://github.com/goose1987/buck-CC-CV/tree/master/magnetics

Only a subset is shown, similar analysis can be extended to a wide range of core types and materials. Core size and winding configuration are discrete and computational time are relative cheap. 
EPCOS/TDK cores

![N87](https://github.com/goose1987/buck-CC-CV/blob/master/magnetics/lossVturn_N87.png)

![N95](https://github.com/goose1987/buck-CC-CV/blob/master/magnetics/lossVturn_N95.png)

![N97](https://github.com/goose1987/buck-CC-CV/blob/master/magnetics/lossVturn_N97.png)

N95 material gave lowest loss overall but not readily available. Go with N87 which is more common
![loss and volume](https://github.com/goose1987/buck-CC-CV/blob/master/magnetics/lossVolumeVcore_N87.png)

Assume that space is at a premium so use EQ25 + PLT, N87 material even at the higher loss

Core : EQ25
Material : N87
Turns : 5
gap : 240 um (mechanical tolerance based on vendor, Elna magnetic can hit +/- 25um)
Leff : 12 uH

## finite element model

15A peak at 12A RMS 

![15A peak current](https://github.com/goose1987/buck-CC-CV/blob/master/magnetics/5T_EQ25_N87_15A.png)

locate winding far from gap to minimize proximity effect
![gap proximity](https://github.com/goose1987/buck-CC-CV/blob/master/FEA/gap_proximity_fx.PNG)