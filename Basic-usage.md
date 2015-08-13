## Configuration

To set up pins connected to the network, edit `one-slave.h`:
```c
// Port number
#define ONE_PORT             2
// Input pin bit
#define ONE_B_IN             5
// Output pin bit
#define ONE_B_OUT            4
```

## Initialization

The following example shows how to initialize two slave 2408 devices:

```c
#include <msp430.h> 
#include <stdint.h>

#include "one-slave.h"
#include "one-2408.h"

static one_device devices[] = {
	{
		.rom = 0x0011223344556600 | ONE_2408_FC,
		.init = &one_2408_init,
		.device = &(one_2408) {
			.port_base = &P1IN
		}
	},
	{
		.rom = 0x0066554433221100 | ONE_2408_FC,
		.init = &one_2408_init,
		.device = &(one_2408) {
			.port_base = &P1IN
		}
	}
};

void main(void) {
	WDTCTL = WDTPW | WDTHOLD;
	one_init(
		(one_device *) &devices,
		ARRAY_SIZE(devices)
	);
	_EINT();
	while (1) {
		one_process_state();
	}
}
```

In this example, `devices` array contains two elements of type `one_device`. You must provide values for the following structure fields while initializing:

|Field|Value|
|-----|-----|
| `rom` | 64-bit device ROM. Leave first and last bytes 00. You should also add OR operator with family code as an operand. CRC gets computed on initialization. |
| `init` | Device init function. Should be provided by a specific emulated device file.
| `device` | Emulated device parameters. In this example, `port_base` is passed to make one-2408 device be able to control the specified port. |

## Compiler

Tested versions:
* Code Composer Studio 6.1.0  
  Note: If you are using an old Launchpad, it might require a [Firmware Update](http://processors.wiki.ti.com/index.php/MSP430_LaunchPad_Firmware_Update) to support msp430g2553
* msp430-gcc 4.6.3