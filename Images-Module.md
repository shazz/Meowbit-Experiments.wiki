## Supported Formats
 - [x] BMP from Meowbit official fork
   - 24bits only
   - no compression
 - [x] GIF - from Meowbit official fork
   - animated only
 - [x] JPEG - modified [picojpeg](https://github.com/PrometheanDesign/picojpeg/tree/master/test)
   - no progressive JPEG
 - [ ] Raw 256, 8bpp indexed palette mode
   - [x] no palette
   - [ ] with custom palette
 - [ ] Raw 16, 4bpp indexed palette 
   - [x] no palette
   - [ ] with custom palette


## API

## Performance

Those number are the processing average time including
- read a file from the SD card
- process the file
- fill the framebuffer's bytearray

Blitting to screen is not included.


| Decoder | Format |    CPU   |    AHB   |   APB1   |   APB2   | Average time in ms | Freq improvement |        Notes       |
|:-------:|:------:|:--------:|:--------:|:--------:|:--------:|:------------------:|:----------------:|:------------------:|
|   bmp   | RGB565 | 56000000 | 56000000 | 14000000 | 28000000 |        72.75       |                  |                    |
|   bmp   | RGB565 | 84000000 | 84000000 | 42000000 | 84000000 |        51.89       |      -28.68%     |                    |
|   jpeg  | RGB565 | 56000000 | 56000000 | 14000000 | 28000000 |       224.88       |                  |                    |
|   jpeg  | RGB565 | 84000000 | 84000000 | 42000000 | 84000000 |       153.26       |      -31.85%     |                    |
|   p16   |  PAL16 | 56000000 | 56000000 | 14000000 | 28000000 |        3.71        |                  |   using f_read()   |
|   p16   |  PAL16 | 84000000 | 84000000 | 42000000 | 84000000 |        3.04        |      -18.10%     |   using f_read()   |
|  p16_py |  PAL16 | 56000000 | 56000000 | 14000000 | 28000000 |        4.37        |                  | using f.readinto() |
|  p16_py |  PAL16 | 84000000 | 84000000 | 42000000 | 84000000 |        3.47        |      -20.58%     | using f.readinto() |
|   p256  | PAL256 | 56000000 | 56000000 | 14000000 | 28000000 |        5.05        |                  |   using f_read()   |
|   p256  | PAL256 | 84000000 | 84000000 | 42000000 | 84000000 |        3.91        |      -22.47%     |   using f_read()   |
| p256_py | PAL256 | 56000000 | 56000000 | 14000000 | 28000000 |        5.68        |                  | using f.readinto() |
| p256_py | PAL256 | 84000000 | 84000000 | 42000000 | 84000000 |        4.34        |      -23.64%     | using f.readinto() |
Reminder: 
 - a frame at 60Hz = 16.66ms / 50Hz = 20ms
 - 25 Fps = 40ms per frame max
