To make the FASTLED library work with ESP8266, you have to add this 2 lines at the top of your code:


`#define FASTLED_INTERRUPT_RETRY_COUNT 0`
#define `FASTLED_ESP8266_RAW_PIN_ORDER`

If your sketch uses the random() function, yo can do this:

`#include <stdlib.h> ` 

and use rand()