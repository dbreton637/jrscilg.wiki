# Setup the CPX
Setting up the CPX to make a measurement is pretty straightforward.
1. Plug in CPX
2. Start up Mu and set it for "Adafruit" mode
3. Bring up the serial terminal
4. Bring in important hardware libraries by entering `from adafruit_circuitplayground import cp`.
5. Import another important software library with `import time`.
After this, you should be good to go.

# Measurements
## Taking a single measurement
This is as simple as `cp.light`, which reads the value of the light sensor (look for the "eyeball" symbol on the CPX board).  It should return a value somewhere between zero (if you're doing this inside a dark closet) and 300 (if you're shining a flashlight directly on the sensor.  While you can hit the "up arrow" key and run `cp.light` again and again manually, this becomes tiresome pretty quickly, and looking at raw numbers is boring.

Can we make the CPX make repetitive measurements for us?  Can we get Mu to plot these results in real time?  The answer to both is 'yes'.

## Taking lots of measurements
To do this, we will use a `while` loop which runs forever, like so:

```python
while True:
  print("(%d)" % cp.light)  # print properly formatted data
  time.sleep(0.2)           # pause between measurements to avoid data flood
```

The result should be a series of numbers scrolling by vertically on the serial monitor.  Once that is going, you can hit the "Plotter" button on Mu and obtain a real-time plot of the measured light intensity.

# Accuracy, Precision and Uncertainty
To get at the main point of this exercise, we ask the question: _how much do we believe in the answer we get from a single reading?_  And what could we do to make our results more believable?

***

This is Ohm's Law:

![f1]

where V is the voltage, I is the current and R is the resistance.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=V=IR