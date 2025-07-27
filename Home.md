This project was born out of a malfunction of a sensor on the I2C bus. I needed a tool to spy on the bus and an UNO R3 was lying in a drawer.

# setup

this software was tested on an UNO R3.

## hardware requirement

It should run on any compatible board. the 16 MHz clock is required. if you have less than 2k byte of RAM, you can lower the dataPool size, you'll acquire less data.

No additional hardware is required.

## software setup

Download I2Cspy.ino in a directory named I2Cspy. Open I2Cspy.ino in ARDUINO IDE and upload the software to the board.

If you begin with ARDUINO IDE, please check [[https://arduino.cc]] for tutorial.

### trigger option

the USE_D6_TRIGGER is provided if you need an external trigger to enable the data acquisition. The software wait a high to low transition of D6 input before looking for a start condition of I2C bus. It may help to record only relevant data from the bus.

### pull-up option

The PULLUP_NEEDED option is provided if you use a voltage shift board to connect a 3.3V I2C bus. Over wise the pull up are already connected to the bus.

# sample output

Here is an excerpt from the initialization sequence of an OLED screen controlled by a SSD1306 (U8x8lib library) obtained from the serial monitor of the ARDUINO IDE.

```
start
0x3C write ack
0x0 ack
0xAE ack
stop

start
0x3C write ack
0x0 ack
0xD5 ack
0x80 ack
stop

start
0x3C write ack
0x0 ack
0xA8 ack
0x3F ack
stop

start
0x3C write ack
0x0 ack
0xD3 ack
0x0 ack
stop

start
0x3C write ack
0x0 ack
0x40 ack
stop
```