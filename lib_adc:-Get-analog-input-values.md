This library handles one or more analog inputs. Start by calling **adc_init()** with the channel(s) you want to use. Then call **adc_val(channel#)** to get the current value, or **adc_avg(channel#)** to get a 4-sample average.

The #defines for the initialization channels are in lib_adc.h This also shows which pins are which channels on the stm8s103 (20 pin SO20) and the stm8s105 (32 pin LQFP32).

For example, if you have an stm8s103 and want to use D2 and D3, your code might look like this:
```c
adc_init(ADC_CH3 | ADC_CH4);
sample1 = adc_val(3);
sample2 = adc_val(4);
```