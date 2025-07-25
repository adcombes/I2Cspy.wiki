# digitalRead vs direct IO

We must periodically read the SDA and SCL signals. The time constraint is given by the clock frequency of 100 kHz, which is 5 µs for a half period. To be safe, the acquisition loop should last less than 2 µs.

The first sketch

```
// UNO port D7 maps on 328P port PD7
// UNO port D8 maps on 328P port PB0
// digitalRead timing test

#include <Arduino.h>

void setup() {
  pinMode(7,OUTPUT);
  pinMode(8,INPUT_PULLUP);    // SDA line
}

volatile unsigned char aa;    // volatile prevent any compiler optimisation

void loop() {
  while (1) {
    PORTD = PORTD & B01111111;
// begin code under test
    aa = digitalRead(8);      // read SDA with arduino library
// end code under test    
    PORTD = PORTD | B10000000;
  }
}
```
The result is digitalRead lasts 2.3 µs

The second sketch

```
// UNO port D7 maps on 328P port PD7
// UNO port D8 maps on 328P port PB0
// direct IO timing test

#include <Arduino.h>

void setup() {
  pinMode(7,OUTPUT);
  pinMode(8,INPUT_PULLUP);    // SDA line
}

volatile unsigned char aa;    // volatile prevent any compiler optimisation

void loop() {
  while (1) {
    PORTD = PORTD & B01111111;
// begin code under test
    aa = PORTB & B00000001;      // read SDA with direct IO
// end code under test    
    PORTD = PORTD | B10000000;
  }
}
```

the result is direct IO lasts 250 ns

Good news, we will be able to make acquisitions that are compatible with the timing constraints of the I2C bus using direct IO.

# indexed array vs pointer

We will memorize the results in a table. What is the fastest technique? Indexing the table or managing a pointer?

the first sketch is

```
// UNO port D7 maps on 328P port PD7
// indexed array access timing test

#include <Arduino.h>

void setup() {
  pinMode(7,OUTPUT);
}

unsigned char aa[256];
volatile unsigned char bb;
short counter = 0;

void loop() {
  while (1) {
    PORTD = PORTD & B01111111;
// begin test timing
    aa[counter] = bb;
    counter ++;
    if (counter == 256) {
      counter = 0;
    }
// end test timing
    PORTD = PORTD | B10000000;
  }
}
```

the result is 1.3 µs

the second sketch is

```
// UNO port D7 maps on 328P port PD7
// pointer memory access timing test

#include <Arduino.h>

void setup() {
  pinMode(7,OUTPUT);
}

unsigned char aa[256];
volatile unsigned char bb;
unsigned char * ptr = aa;
const unsigned char * aa_end = aa+256;

void loop() {
  while (1) {
    PORTD = PORTD & B01111111;
// begin timing test
    *ptr = bb;
    ptr ++;
    if (ptr == aa_end) {
      ptr = aa;
    }
// end timing test
    PORTD = PORTD | B10000000;
  }
}
```

the result is 1.1 µs

We save 200 ns using pointer to access array.

