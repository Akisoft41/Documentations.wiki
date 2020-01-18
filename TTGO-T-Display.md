<a href="images/TTGO-T-Display-pinout.jpg"><img src="images/TTGO-T-Display-pinout.jpg"></a>

Name     |TTGO    |type|gpio   |UART/SPI  |HS        |JTAG|ADC     |TOUCH |RTC
---------|:------:|:--:|-------|----------|----------|----|--------|------|---------
IO0      |BTNL    |I/O |GPIO0  |          |          |    |ADC2_CH1|TOUCH1|RTC_GPIO11
IO2      |2       |I/O |GPIO2  |HSPIWP    |HS2_DATA0 |    |ADC2_CH2|TOUCH2|RTC_GPIO12
IO4      |LCD_BL  |I/O |GPIO4  |HSPIHD    |HS2_DATA1 |    |ADC2_CH0|TOUCH0|RTC_GPIO10 
IO5      |LCD_CS  |I/O |GPIO5  |VSPICS0   |HS1_DATA6 |    |        |      |
IO12     |12      |I/O |GPIO12 |HSPIQ     |HS2_DATA2 |MTDI|ADC2_CH5|TOUCH5|RTC_GPIO15  
IO13     |13      |I/O |GPIO13 |HSPID     |HS2_DATA3 |MTCK|ADC2_CH4|TOUCH4|RTC_GPIO14  
IO14     |PWR_EN  |I/O |GPIO14 |HSPICLK   |HS2_CLK   |MTMS|ADC2_CH6|TOUCH6|RTC_GPIO16  
IO15     |15      |I/O |GPIO15 |HSPICS0   |HS2_CMD   |MTDO|ADC2_CH3|TOUCH3|RTC_GPIO13 
IO16     |LCD_DC  |I/O |GPIO16 |U2RXD     |HS1_DATA4 |    |        |      |
IO17     |17      |I/O |GPIO17 |U2TXD     |HS1_DATA5 |    |        |      |
IO18     |LCD_SCLK|I/O |GPIO18 |VSPICLK   |HS1_DATA7 |    |        |      |
IO19     |LCD_MOSI|I/O |GPIO19 |VSPIQ     |          |    |        |      |
IO21     |21      |I/O |GPIO21 |VSPIHD    |          |    |        |      |
IO23     |LCD_RST |I/O |GPIO23 |VSPID     |HS1_STROBE|    |        |      |
IO25     |25      |I/O |GPIO25 |          |          |    |ADC2_CH8|DAC_1 |RTC_GPIO6
IO26     |26      |I/O |GPIO26 |          |          |    |ADC2_CH9|DAC_2 |RTC_GPIO7
IO27     |27      |I/O |GPIO27 |          |          |    |ADC2_CH7|TOUCH7|RTC_GPIO17
IO32     |32      |I/O |GPIO32 |XTAL_32K_P|          |    |ADC1_CH4|TOUCH9|RTC_GPIO9
IO33     |33      |I/O |GPIO33 |XTAL_32K_N|          |    |ADC1_CH5|TOUCH8|RTC_GPIO8
IO34     |BAT_ADC |I   |GPIO34 |          |          |    |ADC1_CH6|      |RTC_GPIO4
IO35     |BTNR    |I   |GPIO35 |          |          |    |ADC1_CH7|      |RTC_GPIO5
SENSOR_VP|SVP     |I   |GPIO36 |          |          |    |ADC1_CH0|      |RTC_GPIO0
IO37     |37      |I   |GPIO37 |          |          |    |        |      |         
IO38     |38      |I   |GPIO37 |          |          |    |        |      |         
SENSOR_VN|SVN     |I   |GPIO39 |          |          |    |ADC1_CH3|      |RTC_GPIO3


#### Documentation
* [Schema](datasheets/TTGO-T-Display-schema.pdf)
* [Exemple](https://github.com/Xinyuan-LilyGO/TTGO-T-Display)


