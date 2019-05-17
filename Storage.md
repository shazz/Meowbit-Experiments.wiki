# WARNING: this is not official information, only in progress retro-engineering

## Hardware

The Meowbit has 3 storage capabilities:
 - 1 `STM32F401` built-in 512 KB flash, 
 - 1 2MB SPI flash (mounted by default) similar to a Winbound [W25X32](wiki/flash-W25X32.pdf) or a [W25Q80BV](wiki/flash-W25Q80BV.pdf)
 - 1 SD Card reader

### STM32F40 built-in flash

 - 512 KB Flash, not exposed to the applications, reserved to the bootloader

````

````

### SPI Flash

Source code: https://github.com/KittenBot/uf2-meowbit/blob/fat/spiflash.c
Type: W25X32

````
#define FLASH_PAGE_SIZE			256
#define FLASH_SECTOR_SIZE		4096
#define FLASH_SECTOR_COUNT		512
#define FLASH_BLOCK_SIZE		65536
#define FLASH_PAGES_PER_SECTOR	FLASH_SECTOR_SIZE/FLASH_PAGE_SIZE
#define W25X32_CHIPID				0xEF3016
````

 - SPI1 42mhz max, SPI2 21mhz max
 - Using SPI-1: X5-X8, CS, CLK, MISO, MOSI, 3.3v, GND
 - Chip Select (CS) is connected to pin `PB1`

## APIs

### Filesystem

The filesystem can be accessed using the VFS FAT APIs:
 - [VFS](https://github.com/shazz/micropython/blob/master/extmod/vfs.h): to mount, navigate in the VFS
 - [VFS FAT](https://github.com/shazz/micropython/blob/master/extmod/vfs_fat.h)
 - [FatFs](https://github.com/shazz/micropython/blob/master/lib/oofatfs/ff.h): Generic FAT FS Module

### Low Level 

Data can be read at the low level using the SPI API as in the [Example](https://github.com/shazz/micropython/blob/master/examples/meowbit/spiflash.py). This Example shows how to dialog with the SPI Flash:
 - `erase_chip()`
 - `erase()`
 - `read_block()`
 - `write_block()`
 - `getid()`
 - `wait()`

To init the communication with the flash using the SPI-2 bus (high speed), use the following code:
````python
# print("Initializing communication with the 2MB SPI flash")
cs = pyb.Pin('PB1')
cs.init(pyb.Pin.OUT_PP)
cs.high()
v = bytearray(4)
spi = SPI(2, SPI.MASTER, baudrate=42000000, polarity=0, phase=0)
wait()
getid()
````

## Bootloader

At boot, flash is mounted thru USB:
 - `Model`: Kittenbo UF2 Bootloader (42.0)
 - `Size`: 4.1MB
 - `SN`: 0065005A3237510833363831, `UUID`: 0042-0042
 - `Type`: FAT16

When running MicroPython, flash is mounted thru USB:
 - `Model`: uPy microSD Flash (1.00)
 - `Size`: 2.2MB
 - `SN`: 339B388B3237, `UUID`: DED6-76D5
 - `Type`: FAT12

## Performance

See CSV files:

 1. Frequencies impact

 - As the SD Cards use the `SDIO` interface (up to 48MHz), increasing CPU/Bus/DMA/Memory frequencies doesn't make a big difference. Less than 0.85% for bigger blocks.
 - 2MB flash is connected to `SPI2` so frequencies change have a big impact
 - `readinto()` is mostly 2 times faster than read()

Statistics for `readinto()`

 - SD Card:

|   fb  | block size | time in ms | bytes/ms | MB/s |      Bus      |   Interface  |   Type  |
|:-----:|:----------:|:----------:|:--------:|:----:|:-------------:|:------------:|:-------:|
|  4bpp |    10240   |   2.45233  |  4175.62 | 3.98 | APB2 (84 MHz) | SDIO (48MHz) | SD 64GB |
|  8bpp |    20480   |   5.75184  |  3560.60 | 3.40 | APB2 (84 MHz) | SDIO (48MHz) | SD 64GB |
| 16bpp |    40960   |   6.57845  |  6226.39 | 5.94 | APB2 (84 MHz) | SDIO (48MHz) | SD 64GB |

 - SPI Flash:

|   fb  | block size | time in ms | bytes/ms | MB/s |      Bus      |   Interface  |    Type   |
|:-----:|:----------:|:----------:|:--------:|:----:|:-------------:|:------------:|:---------:|
|  4bpp |    10240   |   4.1815   |  2448.88 | 2.34 | APB1 (42 MHz) | SPI2 (21MHz) | Flash 2MB |
|  8bpp |    20480   |   8.32055  |  2461.38 | 2.35 | APB1 (42 MHz) | SPI2 (21MHz) | Flash 2MB |
| 16bpp |    40960   |  16.61015  |  2465.96 | 2.35 | APB1 (42 MHz) | SPI2 (21MHz) | Flash 2MB |

 - SPI Flash

|   fb  | block size | time in ms | bytes/ms | MB/s |      Bus      |  Interface  |    Type   |
|:-----:|:----------:|:----------:|:--------:|:----:|:-------------:|:-----------:|:---------:|
|  4bpp |    10240   |   12.1663  |  841.67  | 0.80 | APB1 (14 MHz) | SPI2 (7MHz) | Flash 2MB |
|  8bpp |    20480   |   24.2449  |  844.71  | 0.81 | APB1 (14 MHz) | SPI2 (7MHz) | Flash 2MB |
| 16bpp |    40960   |   48.4243  |  845.86  | 0.81 | APB1 (14 MHz) | SPI2 (7MHz) | Flash 2MB |

## Source code
 
 - [Meowbit spiflash.py](https://github.com/shazz/micropython/blob/master/examples/meowbit/spiflash.py)
 - [Adafruit W25Q80BV spiflash.py](https://github.com/SpotlightKid/micropython-stm-lib/blob/master/spiflash/spiflash.py)
 - [Adafruit W25Q80BV spiflash.py](https://github.com/manitou48/pyboard/blob/master/spiflash.py)

 