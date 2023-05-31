The board contains two microcontrollers. A STM32F405ZG and an ESP32-WROOM-32 module.  
The one we are interested in is ESP32.

## Flash
Speed : 40MHz  
Mode  : DIO  
Size  : 4MB  

## Partition Table
|ID |Label     | Usage     | Offset   |  Length  |
|---|----------|-----------|:--------:|:--------:|
|0  |nvs       | WiFi data | 0x9000   | 0x4000   |
|1  |otadata   | OTA data  | 0xd000   | 0x2000   |
|2  |phy_init  | RF data   | 0xf000   | 0x1000   |
|3  |ota_0     | OTA app   | 0x10000  | 0x1db000 |
|4  |ota_1     | OTA app   | 0x1f0000 | 0x1db000 |

## GPIO
| ESP32 IO | Function | Connected to |
|----------|----------|----|
|EN |Enable| CON2 pin 3 / STM32 PA11|
|TXD0 | UART TX | CON2 pin 4 / STM32 PA10|
|RXD0 | UART RX | CON2 pin 5 / STM32 PA9|
|IO0 |BOOT| CON2 pin 6|
|IO2 || STM32 PC8|
|IO23 |    | STM32 PA8 |
|IO14 | JTAG MTMS | J1 pin 1|
|IO12 | JTAG MTDI | J1 pin 2|
|IO13 | JTAG MTCK | J1 pin 3|
|IO15 | JTAG MTDO | J1 pin 4|
|IO25 | I2C SCL |TO136 pin 1|
|IO26 | I2C SDA |TO136 pin 2|
|IO33| I/O |TO136 pin 6|

![hard](https://github.com/Benichou34/ESPHome_GoodHome/assets/11752225/43c72251-7ded-4ea1-a3a5-ee193a5032a7)
