`one-slave` library implements 1-wire<sup>1</sup> “link” layer (handling individual timeslots) and “network” layer (SEARCH ROM, MATCH ROM commands, reset sequence and byte-level transfer). These are identical for most 1-wire<sup>1</sup> devices. There is also a device-specific “application” layer which determines emulated device functionality. Its implementation can be found in [devices](https://github.com/resetnow/one-slave/tree/master/one-slave/devices) folder.

Device-specific implementation files use API provided by the library. In order to create a new device, you need to perform the following steps:

1. Create device `.c` and `.h` files in `devices` folder
1. Add family code definition
1. Define a struct type which will hold instantiation parameters and device data
1. Provide the following functions:
    1. `void one_XXXX_process(void * device)` *(XXXX is device name)*: this function will be called after MATCH ROM command selected this device
    1. `void one_XXXX_init(void * device)`: called at startup
    1. `uint8_t one_XXXX_condition(void * device)`: called when conditional search command is received. If your device does not support conditional search, just return 0.
    
    Note: `void * device` is a pointer to a structure defined at step 3. Your implementation should operate on data stored in this structure — think of it as C-style OOP.
1. Instantiate device. See [[Basic usage]] for an example.