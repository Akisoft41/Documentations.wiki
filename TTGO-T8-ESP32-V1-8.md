
<a href="images/TTGO-ESP32-WROVER-B-T8-V1-8.jpg"><img src="images/TTGO-ESP32-WROVER-B-T8-V1-8.jpg" width="200"></a>
<a href="images/TTGO-ESP32-WROVER-B-T8-V1-8-back.jpg"><img src="images/TTGO-ESP32-WROVER-B-T8-V1-8-back.jpg" width="200"></a>
<a href="images/TTGO-ESP32-WROVER-B-T8-V1-8-pin-map.jpg"><img src="images/TTGO-ESP32-WROVER-B-T8-V1-8-pin-map.jpg"></a>

Name     |D1     |type|gpio   |UART/SPI  |HS        |JTAG|ADC     |TOUCH |RTC
---------|------ |:--:|-------|----------|----------|----|--------|------|---------
EN       |RST    |I   |Enable |          |          |    |        |      |Active high
IO0      |0      |I/O |GPIO0  |          |          |    |ADC2_CH1|TOUCH1|RTC_GPIO11
TXD0     |TXD    |I/O |GPIO1  |U0TXD     |          |    |        |      |
IO2      |2/DA0  |I/O |GPIO2  |HSPIWP    |HS2_DATA0 |    |ADC2_CH2|TOUCH2|RTC_GPIO12
RXD0     |RXD    |I/O |GPIO3  |U0RXD     |          |    |        |      |
IO4      |4/DA1  |I/O |GPIO4  |HSPIHD    |HS2_DATA1 |    |ADC2_CH0|TOUCH0|RTC_GPIO10 
IO5      |5      |I/O |GPIO5  |VSPICS0   |HS1_DATA6 |    |        |      |
IO12     |12/DA2 |I/O |GPIO12 |HSPIQ     |HS2_DATA2 |MTDI|ADC2_CH5|TOUCH5|RTC_GPIO15  
IO13     |13/DA3 |I/O |GPIO13 |HSPID     |HS2_DATA3 |MTCK|ADC2_CH4|TOUCH4|RTC_GPIO14  
IO14     |14/CLK |I/O |GPIO14 |HSPICLK   |HS2_CLK   |MTMS|ADC2_CH6|TOUCH6|RTC_GPIO16  
IO15     |15/CMD |I/O |GPIO15 |HSPICS0   |HS2_CMD   |MTDO|ADC2_CH3|TOUCH3|RTC_GPIO13 
IO16     |?      |I/O |GPIO16 |U2RXD     |HS1_DATA4 |    |        |      |
IO17     |?      |I/O |GPIO17 |U2TXD     |HS1_DATA5 |    |        |      |
IO18     |18     |I/O |GPIO18 |VSPICLK   |HS1_DATA7 |    |        |      |
IO19     |19     |I/O |GPIO19 |VSPIQ     |          |    |        |      |
IO21     |21     |I/O |GPIO21 |VSPIHD    |          |    |        |      |
IO22     |22     |I/O |GPIO22 |VSPIWP    |          |    |        |      |
IO23     |23     |I/O |GPIO23 |VSPID     |HS1_STROBE|    |        |      |
IO25     |25     |I/O |GPIO25 |          |          |    |ADC2_CH8|DAC_1 |RTC_GPIO6
IO26     |26     |I/O |GPIO26 |          |          |    |ADC2_CH9|DAC_2 |RTC_GPIO7
IO27     |27     |I/O |GPIO27 |          |          |    |ADC2_CH7|TOUCH7|RTC_GPIO17
IO32     |32     |I/O |GPIO32 |XTAL_32K_P|          |    |ADC1_CH4|TOUCH9|RTC_GPIO9
IO33     |33     |I/O |GPIO33 |XTAL_32K_N|          |    |ADC1_CH5|TOUCH8|RTC_GPIO8
IO34     |34     |I   |GPIO34 |          |          |    |ADC1_CH6|      |RTC_GPIO4
IO35     |35     |I   |GPIO35 |          |          |    |ADC1_CH7|      |RTC_GPIO5
SENSOR_VP|VP     |I   |GPIO36 |          |          |    |ADC1_CH0|      |RTC_GPIO0
SENSOR_VN|VN     |I   |GPIO39 |          |          |    |ADC1_CH3|      |RTC_GPIO3


#### Documentation
* [Schema V1.7](datasheets/T8-Schematic.pdf)
* <a href="datasheets/T8-Schematic.pdf">Schema V1.7</a>
* [LilyGO / TTGO-T8-ESP32](https://github.com/LilyGO/TTGO-T8-ESP32)
