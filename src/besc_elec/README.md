# NOTES FROM CREATOR

### Datasheets:
- DRV8323 Gate Driver https://www.ti.com/lit/ds/symlink/drv8323.pdf

### Notes:
- Phase -> HRTIM timer -> ADC -> HRTIM ADC trigger:
    - Phase A: Timer B (PA10/PA11), ADC4, trigger 4
    - Phase B: Timer E (PC8/PC9),   ADC1, trigger 5
    - Phase C: Timer C (PB12/PB13), ADC5, trigger 1
- Each phase ADC: current = injected rank 1, voltage = injected rank 2.
- Phase B current (PC0, ADC1_IN6) is on a slow channel - may need a longer
  sample time than 6.5 cycles.
- EEPROM I2C4 pull-ups (R113/R114) only needed for 400 kHz, otherwise DNP
  and use internal pull-ups at 100 kHz.
- VREFBUF = 2.9 V (ADC full scale).
- DRV_CAL is on PB4, which is pulled up at reset (JTAG NJTRST) - drive low in init.