
## ESP32

ESP32 is a single 2.4 GHz Wi-Fi-and-Bluetooth combo chip.
<a href="ESP32-D0WD"><img src="images/ESP32-D0WD-s.png"></a>

#### CPU and Memory
* SoCs 48 pins
* Xtensa® single-/dual-core 32-bit LX6 microprocessor(s), up to 600 MIPS (200 MIPS for ESP32-S0WD, 400
MIPS for ESP32-D2WD)
* 448 KB ROM
* 520 KB SRAM
* 16 KB SRAM in RTC
* RTC and Low-Power Management

#### Radio
* Wi-Fi 802.11b/g/n
* Bluetooth v4.2 BR / EDR and BLE

#### Peripherals and Sensors
* 34 GPIO (tous ne sont pas disponibles)
* IOMUX
* 12-bit SAR ADCs, supports measurements on 18 channels
* Hall Sensor
* 2x 8-bit DAC
* 10x capacitive-sensing GPIOs
* Ultra-Low-Power Co-processor
* Ethernet MAC Interface
* SD/SDIO/MMC Host Controller
* SDIO/SPI Slave Controller (jamais utilisé)
* 3x UART
* 2x I²C
* 2x I²S (Sound)
* Infrared Remote Controller
* Pulse Counter, 8 channels x 4 signals
* PWM
* LED PWM, 16 independent channels
* 3x SPIs
  * SPI: flash/SRAM chips
  * HSPI - VSPI: 1/2/4 bits
* Accelerator for AES, SHA, RSA and ECC

#### Modèles
SoC              |Core       |Package (mm)|Flash|CPU frequency
-----------------|-----------|:----------:|:---:|:-----------:
ESP32-D0WD       |Dual core  |  QFN 5x5   | N/A | 240 MHz
ESP32-D0WDQ6     |Dual core  |  QFN 6x6   | N/A | 240 MHz
ESP32-D2WD       |Dual core  |  QFN 5x5   | 2MB | 160 MHz
ESP32-U4WDH      |Single Core|  QFN 5x5   | 4MB | 
ESP32-S0WD       |Single core|  QFN 5x5   | N/A | 160 MHz
ESP32-PICO-D4    |Dual Core  |  LGA 7x7   | 4MB | 240 MHz
**ESP32-PICO-V3  |Dual core  |  LGA 7x7   | 4MB | 240 MHz
**ESP32-D0WD-V3  |Dual Core  |  QFN 5x5   | N/A | 240 MHz
**ESP32-D0WDQ6-V3|Dual Core  |  QFN 6x6   | N/A | 240 MHz
***ESP32-S2      |Single core|  QFN 7x7   | N/A | 240 MHz

** Nouvelle version avec ECO V3.\
*** Nouvelle version single core LX7, 56 pins, sans Bluetooch mais une interface full-speed USB OTG.

Référence: [Espressif](https://www.espressif.com/en/products/hardware/socs)

#### Datasheet
* [ESP32 Series](datasheets/esp32_datasheet_en.pdf):
Présentation des différentes fonctionnalités.
* [ESP32-PICO-D4](datasheets/esp32-pico-d4_datasheet_en.pdf):
Présentation du ESP32-PICO-D4.
* [ESP32-S2](datasheets/esp32-s2_datasheet_en.pdf):
Tout nouveau dans la série, la documentation est encore en version beta.
* [ESP32 Technical Reference Manual](datasheets/esp32_technical_reference_manual_en.pdf):
Description détaillée des fonctionnalités.\
Le plus intéressant.
* [ECO V3](datasheets/ESP32_ECO_V3_User_Guide__EN.pdf):
Présente les nouveautés de la version V3: correction de bugs hardware.

Toute la documentation d'Espressif: [Documents](https://www.espressif.com/en/support/download/documents)

------------------------------------------------------------


## ESP32-WROOM-32 module
<a href="ESP32-WROOM-32"><img src="images/esp32-wroom-32-01-2-1_1.png" width="100"></a>

Module intégrant un chip ESP32 et de la mémoire flash.

Module            |Chip Embedded|Flash   |Antenna      
------------------|-------------|:------:|:-----------:
ESP32-WROOM-32    |ESP32-D0WDQ6 |4MB     |PCB antenna  
ESP32-WROOM-32SE  |ESP32-D0WD   |4MB     |IPEX antenna 
ESP32-WROOM-32D   |ESP32-D0WD   |4,8,16MB|PCB antenna  
ESP32-WROOM-32U   |ESP32-D0WD   |4,8,16MB|IPEX antenna 
**ESP32-WROOM-32E |ESP32-D0WD-V3|4,8,16MB|PCB antenna  
**ESP32-WROOM-32UE|ESP32-D0WD-V3|4,8,16MB|IPEX antenna 

** Nouvelle version avec ECO V3.

Référence: [espressif](https://www.espressif.com/en/products/hardware/modules)


#### Datasheet
Présentation du module, avec le schéma interne.
* [ESP32-WROOM-32](datasheets/esp32-wroom-32_datasheet_en.pdf)
* [ESP32-WROOM-32D & ESP32-WROOM-32U](datasheets/esp32-wroom-32d_esp32-wroom-32u_datasheet_en.pdf)
* [ESP32-WROOM-32SE](datasheets/esp32-wroom-32se_datasheet_en.pdf)

#### Board
* [ESP32-DevKitC](ESP32-DevKitC)
<a href="ESP32-DevKitC"><img src="images/esp32-devkitc-functional-overview.jpg" width="200"></a>\
Module de référence proposé par Espressif.

* [ESP32-DEVKIT](ESP32-DEVKIT)
<a href="ESP32-DOIT-DEVKIT-V1-30"><img src="images/DOIT-ESP32-Development-Board.jpg" width="200"></a>\
Il existe beaucoup de boards avec un connecteur à 30 pins.\
Généralement compatile entre elles au niveau des pins.

* [ESPDuino-32](ESPDuino32)
<a href="ESPDuino32"><img src="images/ESPDuino32.png" width="100"></a>\
Board avec connecteurs compatile Arduino.

* [ESP32-d1-mini](ESP32-D1-mini)
<a href="esp32-d1-mini"><img src="images/ESP32-D1-MINI-1.jpg" width="100"></a>\
Board avec connecteurs compatile Wemos D1-mini.

* [TTGO-T-Display](TTGO-T-Display)
<a href="esp32-d1-mini"><img src="images/TTGO-T-Display.jpg" width="100"></a>\
Board avec connecteurs compatile Wemos D1-mini.


------------------------------------------------------------


## ESP32-WROVER module
<a href="ESP32-WROOM-32"><img src="images/esp32-wrover.png" width="100"></a>

Module intégrant un chip ESP32, de la mémoire flash et de la mémoire PSRAM.

Module            |Chip Embedded| Flash  | PSRAM  |Antenna      
------------------|-------------|:------:|:------:|:-----------:
ESP32-WROVER      |ESP32-D0WDQ6 |4MB     |  8MB   |PCB antenna
ESP32-WROVER-I    |ESP32-D0WDQ6 |4MB     |  8MB   |IPEX antenna
ESP32-WROVER-B    |ESP32-D0WD   |4,8,16MB|  8MB   |PCB antenna
ESP32-WROVER-IB   |ESP32-D0WD   |4,8,16MB|  8MB   |IPEX antenna
**ESP32-WROVER-E  |ESP32-D0WD-V3|4,8,16MB|  8MB   |PCB antenna
**ESP32-WROVER-IE |ESP32-D0WD-V3|4,8,16MB|  8MB   |IPEX antenna

** Nouvelle version avec ECO V3.

Référence: [espressif](https://www.espressif.com/en/products/hardware/modules)

#### Datasheet
* [ESP32-WROVER](datasheets/esp32-wrover_datasheet_en.pdf)
* [ESP32-WROVER-B](datasheets/esp32-wrover-b_datasheet_en.pdf)

#### Board
* [ESP-WROVER-KIT](ESP-WROVER-KIT)
<a href="ESP32-DevKitC"><img src="images/esp-wrover-kit-v4.1-layout-front.png" width="200"></a>
<a href="ESP32-DevKitC"><img src="images/esp-wrover-kit-v4.1-layout-back.png" width="200"></a>\
Module de référence proposé par Espressif: LCD, carte SD et débugger JTAG sont inclus.
 
* [TTGO-T8-ESP32 V1.1 - V1.3 - V1.7](TTGO-T8-ESP32.md)
* [TTGO-T8-ESP32-V1.8.md](TTGO-T8-ESP32-V1.8.md)
<a href="TTGO-T8-ESP32-V1.8.md"><img src="images/TTGO-ESP32-WROVER-B-T8-V1-8.jpg" height="200"></a>


------------------------------------------------------------


## Outils de dévelopement
* [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/index.html)\
Espressif fournit les routines de bas niveau pour tous les périphériques,
ainsi que l'implémantation de FreeRTOS, permettant d'utiliser les 2 corps du procésseur.\
Espressif fourni egalement un environnement de développement.

* [Arduino](https://www.arduino.cc/)\
Le plus connu des environnement de développement supporte aussi les ESP32.

* [PlatformIO](https://platformio.org/)\
PlatformIO IDE permet de développer (et debuger!) depuis Visual Studio Code.



