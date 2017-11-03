Welcome to the buck-CC-CV wiki!

## Switching frequency

GaN have very small surface area to dissipate heat. In addition, for high voltage step down in a buck, switching losses dominate. Goal is to operate at the highest frequency for the smallest passives. Max switching frequency is bound by max allowable loss of the high side FET

![high side FET loss vs. switching frequency](https://github.com/goose1987/buck-CC-CV/blob/master/trades/hsloss_v_fsw.png)

Comparing 3 200V eGaN devices shows EPC2010C as the best candidate for the application

Fsw max ~= 475 kHz