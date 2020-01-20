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
To get at the main point of this exercise, we ask the question: _how much do we believe in the answer we get from a single reading?_  

A short dataset of mine from a fairly dark room looks like this:

![image](https://user-images.githubusercontent.com/58796859/72694424-eb303580-3b02-11ea-8b84-f55e9c48e575.png)

Mainly 3's but occasionally some 2's and 4's are thrown in there.  Why?  Why do our data fluctuate, when it appears (to our eyes, at least) that the lighting is quite steady?  There are at least two answers:
* In the end, the CPX is simply measuring _a voltage_ and the voltage being measured always has some noise associated with it.
* Not all lights are actually ON all the time.  Incandescent bulbs have a constant glow, but florescent bulbs turn ON and OFF over 60 times per second, and some dimmable LED light sources are the same way.  The CPX measurement happens very quickly, and if it happens to fall during a time where the light source is off, even momentarily, it may detect a much lower light signal.  If the next measurement occurs when the light source is on, then we can see large and rapid changes in the observed light intensity. 


What could we do to make our results more believable?

***

This is Ohm's Law:

![f1]

where V is the voltage, I is the current and R is the resistance.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=V=IR