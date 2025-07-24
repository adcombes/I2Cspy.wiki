# why measure timing

To be able to design the code, it is necessary to know the execution time of instruction sequences.

This allows for eliminating or validating options.

# how measure timing

There are several ways to make these measurements.

I only present here the one I used: connect an oscilloscope to a digital output (in this case D7) and create sketches based on what I want to test.

[[https://github.com/adcombes/I2Cspy/blob/main/images/I2Cspy%20debugging.jpg]]

The UNO is connected to a computer running ARDUINO IDE with USB.

Visit arduino site for any documentation about UNO, scketchs, uploading program ... [[https://arduino.cc]]

# the basic loop

here after is the sketch

```
// UNO port D7 maps on 328P port PD7
// direct IO timing test

#include <Arduino.h>

void setup() {
  pinMode(7,OUTPUT);
}

void loop() {
  while (1) {
    PORTD = PORTD & B01111111;
// insert code under test here
    PORTD = PORTD | B10000000;
  }
}
```

and the result is

[[https://github.com/adcombes/I2Cspy/blob/main/images/debug%20timing.jpg]]

The direct manipulation of the digital port lasts about 100 ns. The while jump lasts about 150 ns.