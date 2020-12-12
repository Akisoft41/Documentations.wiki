
<a href="images/ESP32-D1-MINI-1.jpg"><img src="images/ESP32-D1-MINI-1.jpg" width="200"></a>
<a href="images/ESP32-D1-MINI-2.jpg"><img src="images/ESP32-D1-MINI-2.jpg" width="200"></a>
<a href="images/esp32-d1-mini-kit-Pinout.jpg"><img src="images/esp32-d1-mini-kit-Pinout.jpg"></a>

Name     |D1     |type|gpio   |UART/SPI  |HS        |JTAG|ADC     |TOUCH |RTC
---------|------ |:--:|-------|----------|----------|----|--------|------|---------
EN       |RST    |I   |Enable |          |          |    |        |      |Active high
IO0      |IO0    |I/O |GPIO0  |          |          |    |ADC2_CH1|TOUCH1|RTC_GPIO11
TXD0     |TXD    |I/O |GPIO1  |U0TXD     |          |    |        |      |
IO2      |IO2    |I/O |GPIO2  |HSPIWP    |HS2_DATA0 |    |ADC2_CH2|TOUCH2|RTC_GPIO12
RXD0     |RXD    |I/O |GPIO3  |U0RXD     |          |    |        |      |
IO4      |IO4    |I/O |GPIO4  |HSPIHD    |HS2_DATA1 |    |ADC2_CH0|TOUCH0|RTC_GPIO10 
IO5      |D8/SS  |I/O |GPIO5  |VSPICS0   |HS1_DATA6 |    |        |      |
IO12     |TDI    |I/O |GPIO12 |HSPIQ     |HS2_DATA2 |MTDI|ADC2_CH5|TOUCH5|RTC_GPIO15  
IO13     |TCK    |I/O |GPIO13 |HSPID     |HS2_DATA3 |MTCK|ADC2_CH4|TOUCH4|RTC_GPIO14  
IO14     |TMS    |I/O |GPIO14 |HSPICLK   |HS2_CLK   |MTMS|ADC2_CH6|TOUCH6|RTC_GPIO16  
IO15     |TDO    |I/O |GPIO15 |HSPICS0   |HS2_CMD   |MTDO|ADC2_CH3|TOUCH3|RTC_GPIO13 
IO16     |D4     |I/O |GPIO16 |U2RXD     |HS1_DATA4 |    |        |      |
IO17     |D3     |I/O |GPIO17 |U2TXD     |HS1_DATA5 |    |        |      |
IO18     |D5/SCK |I/O |GPIO18 |VSPICLK   |HS1_DATA7 |    |        |      |
IO19     |D6/MISO|I/O |GPIO19 |VSPIQ     |          |    |        |      |
IO21     |D2/SDA |I/O |GPIO21 |VSPIHD    |          |    |        |      |
IO22     |D1/SCL |I/O |GPIO22 |VSPIWP    |          |    |        |      |
IO23     |D7/MOSI|I/O |GPIO23 |VSPID     |HS1_STROBE|    |        |      |
IO25     |IO25   |I/O |GPIO25 |          |          |    |ADC2_CH8|DAC_1 |RTC_GPIO6
IO26     |D0     |I/O |GPIO26 |          |          |    |ADC2_CH9|DAC_2 |RTC_GPIO7
IO27     |IO27   |I/O |GPIO27 |          |          |    |ADC2_CH7|TOUCH7|RTC_GPIO17
IO32     |IO32   |I/O |GPIO32 |XTAL_32K_P|          |    |ADC1_CH4|TOUCH9|RTC_GPIO9
IO33     |IO33   |I/O |GPIO33 |XTAL_32K_N|          |    |ADC1_CH5|TOUCH8|RTC_GPIO8
IO34     |IO34   |I   |GPIO34 |          |          |    |ADC1_CH6|      |RTC_GPIO4
IO35     |IO35   |I   |GPIO35 |          |          |    |ADC1_CH7|      |RTC_GPIO5
SENSOR_VP|A0/SVP |I   |GPIO36 |          |          |    |ADC1_CH0|      |RTC_GPIO0
SENSOR_VN|SVN    |I   |GPIO39 |          |          |    |ADC1_CH3|      |RTC_GPIO3

Note: GPIO6 à GPIO11 sont utilisés pour la FLASH, ne pas utiliser.

