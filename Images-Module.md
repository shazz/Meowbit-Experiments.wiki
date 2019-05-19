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


| decoder | format |    CPU   |    AHB   |   APB1   |   APB2   | average time in ms |
|:-------:|:------:|:--------:|:--------:|:--------:|:--------:|:------------------:|
|   jpeg  | RGB565 | 56000000 | 56000000 | 14000000 | 28000000 |       225.893      |
|   bmp   | RGB565 | 56000000 | 56000000 | 14000000 | 28000000 |       72.9034      |
|   jpeg  | RGB565 | 84000000 | 84000000 | 42000000 | 84000000 |      153.8627      |
|   bmp   | RGB565 | 84000000 | 84000000 | 42000000 | 84000000 |       52.0069      |

Reminder: 
 - a frame at 60Hz = 16.66ms / 50Hz = 20ms
 - 25 Fps = 40ms per frame max
