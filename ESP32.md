Cartes de développement basés sur ESP32

## ESP32

ESP32 is a single 2.4 GHz Wi-Fi-and-Bluetooth combo chip.

#### CPU and Memory
* Xtensa® single-/dual-core 32-bit LX6 microprocessor(s), up to 600 MIPS (200 MIPS for ESP32-S0WD, 400
MIPS for ESP32-D2WD)
* Two CPU cores
* 448 KB ROM
* 520 KB SRAM
* 16 KB SRAM in RTC
* QSPI supports multiple flash/SRAM chips

#### Modèles
Ordering code|Core|Embedded flash|Connection|Package
--|--|--|--|
ESP32-D0WDQ6|Dual core|No embedded flash|Wi-Fi b/g/n + BT/BLE Dual Mode|QFN 6*6
ESP32-D0WD|Dual core|No embedded flash|Wi-Fi b/g/n + BT/BLE Dual Mode|QFN 5*5
ESP32-D2WD|Dual core|16-Mbit embedded flash (40 MHz)|Wi-Fi b/g/n + BT/BLE Dual Mode|QFN 5*5
ESP32-S0WD|Single core|No embedded flash|Wi-Fi b/g/n + BT/BLE Dual Mode|QFN 5*5

#### Datasheet
* [ESP32 Series](datasheets/esp32_datasheet_en.pdf):
Présentation des différentes fonctionnalités.

------------------------------------------------------------


## ESP32-WROOM-32

Module intégrant un chip ESP32 et de la mémoire flash.


#### Datasheet
* [ESP32-WROOM-32](datasheets/esp32-wroom-32_datasheet_en.pdf):
  * Chip ESP32-D0WDQ6
  * 4MB SPI flash.
* [ESP32-WROOM-32D & ESP32-WROOM-32U](datasheets/esp32-wroom-32d_esp32-wroom-32u_datasheet_en.pdf)
  * Chip ESP32-D0WD
  * 4MB SPI flash.
  * ESP32-WROOM-32D: onboard antenna
  * ESP32-WROOM-32U: U.FL connector
* [ESP32-WROOM-32SE](datasheets/esp32-wroom-32se_datasheet_en.pdf)
  * Chip ESP32-D0WD
  * 4MB SPI flash.
  * Built-in ATECC608A chip, which acts as a secure storage for device certificates.

#### Modules
* [ESP32-DOIT-DEVKIT-V1 30 pins](ESP32-DOIT-DEVKIT-V1-30)
<a href="ESP32-DOIT-DEVKIT-V1-30"><img src="images/ESP32-DOIT-DEVKIT-V1-Board-Pinout-30-GPIOs.png" width="200"></a>

* [ESP32-DOIT-DEVKIT-V1 36 pins](ESP32-DOIT-DEVKIT-V1-36)
<a href="ESP32-DOIT-DEVKIT-V1-36"><img src="images/ESP32-DOIT-DEVKIT-V1-Board-Pinout-36-GPIOs.jpg" width="200"></a>

* [ESPDuino-32](ESPDuino32)
<a href="ESPDuino32"><img src="images/ESPDuino32.png" width="100"></a>

* [ESP32-d1-mini](esp32-d1-mini)
<a href="esp32-d1-mini"><img src="images/ESP32-D1-MINI-1.jpg" width="100"></a>


------------------------------------------------------------


## ESP32-WROVER

Module intégrant un chip ESP32, de la mémoire flash et de la mémoire PSRAM.

#### Datasheet
* [ESP32-WROVER](datasheets/esp32-wrover_datasheet_en.pdf)
* [ESP32-WROVER-B](datasheets/esp32-wrover-b_datasheet_en.pdf)


