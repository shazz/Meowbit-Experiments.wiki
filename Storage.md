# WARNING: this is not official information, only in progress retro-engineering

## Hardware

The Meowbit has 3 storage capabilities:
 - 1 STM32F401 built-in 512 KB flash, 
 - 1 2 MB SPI flash (mounted by default) similar to a [Winbound W25Q16BV](https://media.digikey.com/pdf/Data%20Sheets/Winbond%20PDFs/W25Q16BV.pdf)
 - 1 SD Card reader

### SPI Flash

 - SPI-1 42mhz max, SPI-2 21mhz max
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
 - erase_chip()
 - erase()
 - read_block()
 - write_block()
 - getid()
 - wait()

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
 - Model: Kittenbo UF2 Bootloader (42.0)
 - Size: 4.1MB
 - SN: 0065005A3237510833363831, UUID: 0042-0042
 - Type: FAT16

When running MicroPython, flash is mounted thru USB:
 - Model: uPy microSD Flash (1.00)
 - Size: 2.2MB
 - SN: 339B388B3237, UUID: DED6-76D5
 - Type: FAT12

## Performance

See CSV files:
- Increasing CPU/Bus/DMA/Memory frequencies doesn't make a big difference. Less than 0.85% for bigger blocks
- readinto() is mostly 2 times faster than read()

Stats at max CPU/RAM/BUSes frequencies on a 64GB SD Card:

|   fb  | block size | time in ms | bytes/ms |
|:-----:|:----------:|:----------:|:--------:|
|  4bpp |    10240   |   2.45233  |  4175.62 |
|  8bpp |    20480   |   5.75184  |  3560.60 |
| 16bpp |    40960   |   6.57845  |  6226.39 |

## Source code
 
 - [Meowbit spiflash.py](https://github.com/shazz/micropython/blob/master/examples/meowbit/spiflash.py)
 - [Adafruit W25Q80BV spiflash.py](https://github.com/SpotlightKid/micropython-stm-lib/blob/master/spiflash/spiflash.py)
 - [Adafruit W25Q80BV spiflash.py](https://github.com/manitou48/pyboard/blob/master/spiflash.py)

 