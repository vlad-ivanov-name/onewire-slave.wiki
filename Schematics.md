Since 1-wire<sup>1</sup> requires an open-drain driver and uses 5v logic level, some additional hardware is needed.

<img src="https://rawgit.com/resetnow/one-slave/master/hardware/main.svg" alt="Hardware schematics" width="400">

Part | Description
------------ | -------------
IC1 | Any 3.3v LDO. Required if you plan to power the microcontroller from the 1-wire line
Q1 | Can be replaced too, check RDS(on) and operating voltage