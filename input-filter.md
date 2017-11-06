make some arbitrary assumption to constrain design

**Assumption**
* output ripple : 20mVpp
* input current ripple : 50mVpp

Since high voltage(100V+) ceramics are difficult to procure, use an parallel R+L damping to minimize input capacitance requirements.

calculations : https://github.com/goose1987/buck-CC-CV/blob/master/stability/input_filter.m

plot of filter impedance and converter input impedance at different output loading

![](https://github.com/goose1987/buck-CC-CV/blob/master/stability/ZfilterVinputZ.png)

current attenuation through filter

![](https://github.com/goose1987/buck-CC-CV/blob/master/stability/attenuation.png)
