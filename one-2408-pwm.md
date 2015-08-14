Device acts as [[one-2408]], but instead of driving GPIO port output register value is used to control PWM output duty cycle.

Parameters:

|Field|Value|
|-----|-----|
|one_2408_pwm.port_base|Memory offset of the set of registers controlling the output port. Refer to a specific device datasheet for further info. Example value: `&P1IN`|
|one_2408_pwm.out_bit|Output pin bit|

There is a limitation: only two devices of this type can be instantiated. Also, note that output pin must support timer CCR function.