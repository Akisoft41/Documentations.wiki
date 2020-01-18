
<a href="images/esp32-devkitc-functional-overview.jpg"><img src="images/esp32-devkitc-functional-overview.jpg"></a>

Disponible avec un des module ESP32

#### Note
The pins D0, D1, D2, D3, CMD and CLK are used internally for communication between ESP32 and SPI flash memory. 
They are grouped on both sides near the USB connector. 
Avoid using these pins, as it may disrupt access to the SPI flash memory / SPI RAM.

#### Documentation
* [Schema](datasheets/esp32_devkitc_v4-sch.pdf)
* [Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/hw-reference/get-started-devkitc.html)
