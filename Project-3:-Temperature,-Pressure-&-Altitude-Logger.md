# Hardware
We are using the BMP280 pressure and temperature sensor, purchased from Adafruit for $10.
The wiring is straightforward:

|CPX |SENSOR|WIRE COLOR|PURPOSE|
|----|------|----------|-------|
|3.3V | VIN | red | power|
GND -- GND -- black -- ground
SCL -- SCK -- green -- serial clock
SDA -- SDI -- white -- serial data

We fabricated a wiring harness to connect the sensor to a 1 m long section of wire so that the sensor could be held away from our body heat, and thus give a more accurate reading.