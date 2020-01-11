# Hardware
We are using the BMP280 pressure and temperature sensor, purchased from Adafruit for $10, and connecting it to the Circuit Playground Express (CPX).  The wiring is straightforward, as we are using the I2C wiring setup described [here](https://learn.adafruit.com/adafruit-bmp280-barometric-pressure-plus-temperature-sensor-breakout/circuitpython-test).

|CPX |SENSOR|WIRE COLOR|PURPOSE|
|----|------|----------|-------|
|3.3V | VIN | red | power|
|GND | GND | black | ground|
|SCL | SCK | green | serial clock|
|SDA | SDI | white | serial data|

We fabricated a wiring harness to connect the sensor to a 1 m long section of wire so that the sensor could be held away from our body heat, and thus give a more accurate reading.

# Software
The code for this project is fairly similar to the on-board temperature logger developed earlier:

`
# tpalogger.py -- temperature, pressure, altitude logger
# using BPM280 sensor and CPX
# Daniel J. Breton, 11 Jan 2020

import time
import board
import busio
import adafruit_bmp280
from adafruit_circuitplayground.express import cpx

# Create library object using our Bus I2C port
i2c = busio.I2C(board.SCL, board.SDA)
bmp280 = adafruit_bmp280.Adafruit_BMP280_I2C(i2c)

# change this to match the location's pressure (hPa) at sea level
# find this number locally at
# https://forecast.weather.gov/MapClick.php?lat=43.81040000000007&lon=-72.15544999999997#.XhnlGuF7k5k
bmp280.sea_level_pressure = 1018.9  # mb = hPa

sup = time.time()  # startup time, seconds since epoch

# endless loop
while True:
    cpx.red_led = True  # turn on red led while collecting data
    cpx.play_tone(1000,0.10)  # beep!  1000 Hz tone, for 0.1 sec duration

    # open up a file for data storage
    fh = open("data.txt","a")  # "a" is for append
    
    #get current time
    now = time.time()

    # build output string
    str = "%d,%0.1f,%0.1f,%0.2f\n" % (now-sup, bmp280.temperature,bmp280.pressure,bmp280.altitude)
    
    # turn off red led to let user know it is safe to turn off power
    cpx.red_led = False

    # write output string to file
    fh.write(str)
    # close file to avoid file corruption
    fh.close()
        
    # pause in-between measurements
    time.sleep(60)  # 60 sec = 1 min
`

# Initial field testing
When we were outside, we could not see red LED which indicated that the system was working... and so we concluded (wrongly) that something was wrong.  We returned home and added an audible "beep" to the code, indicating when measurement & storage were happening.  This was much more satisfactory.

# Results
