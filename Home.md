# **Hello!** This is my first page on WIKI!
## CD_Card
## Measuring temperature



### Used components:
* Micro SD Card Module For Arduino

![](https://my-test-11.slatic.net/p/2/micro-sd-tf-card-reader-module-compatible-for-arduino-rpi-avr-6129-414386881-a438f9d66208e7dd5a988ef813b711df-product.jpg)
* Termistor

![](https://www.kitronik.co.uk/media/catalog/product/cache/1/small_image/200x/9df78eab33525d08d6e5fb8d27136e95/c/3/c3006-2k2_large_22k_thermistor.jpg)
* Arduino MEGA 2560

![](https://potentiallabs.com/cart/image/cache/catalog/Arduino%20Kits/Arduino_Mega_2560_India-200x200.jpg)

### Where you can buy it

1. [Micro SD card module](https://potentiallabs.com/cart/buy-micro-sd-card-module-online-hyderabad-india) 
2. [Arduino MEGA 2560](https:/gme.sk/vyvojovy-kit-arduino-mega-adk)
3. [Termistor](https://gme.sk/termistor-ntc-ntc-640-12k)

> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps.

## How to make it

### SC card module

The **_micro SD card_** breakout board is a peripheral that is compatible with the Arduino MEGA 2560. However, we need to use the library for that specified, namely _<SPI.h>_ and _<SD.h>_. The adapter itself has **CS** (~~chip select~~), **SCK** (~~serial clock~~), **MOSI** (~~master-out, slave-in~~),**MISO** (~~master-in, slave-out~~) to power.

You can download on this websites:

[<SPI.h>](https://github.com/PaulStoffregen/SPI)

[<SD.h>](https://github.com/arduino-libraries/SD)

### Faetures:

1. Input Voltage: 3.3V/5V
2. With all SD SPI Pins out :MOSI,SCK, MISO and CS ,for further connection
3. Through programming, you can read and write to the SD card using your arduino
4. Make your SD application more easier and simple
5. Communicate with Arduino using SPI interface
6. Only use 4 I/O pins on the Arduino

1. First list item
    - First nested list item
     - Second nested list item

### Diagram above shows the simple connection between Micro SD Card Module and Arduino MEGA 2560:

* Connect VCC with 3,3V in the Arduino.
* Then, connect the GND of SD card to the ground of Arduino.
* Connect CS to pin 53
* Connect SCK to pin 52
* MOSI connect to the pin 51
* Lastly, connect MISO to pin 50

### Connection table

| Pin Out  | Arduino pinns |
| ------------- | ------------- |
| VCC | 3,3V  |
| GND  | GND  |
| CS  | 53  |
| SCK  | 52  |
| MOSI  | 51  |
| MISO  | 50  |

You can include library using this code:

`#include <SPI.h>`

 `#include <SD.h>`

You can download PDF:

[SD_Card.pdf](https://github.com/Cortan/SD_Card_Temperature/blob/master/SD%20katra.pdf)