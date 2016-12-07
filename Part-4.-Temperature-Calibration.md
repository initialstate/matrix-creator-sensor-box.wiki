You may notice that your Matrix's temperature readings seem a bit high - that's because they are. The culprit is the heat generated from the Pi’s CPU heating up the air around the Matrix when it is sitting on top of the Pi.

The Humidity sensor claims to calibrate its raw temperature reading, but it does so off of a single number. Since the CPU temperature is affecting the reading, it will fluctuate, not remain constant. To make the temperature sensor useful, we need to either get the Matrix away from the Pi (which would eliminate the important benefit of being a compact solution) or try to calibrate the temperature sensor reading. The CPU is the primary cause of the parasitic heat affecting our temperature sensor, so we need to figure out the correlation. 

[When reviewing the Enviro pHAT for the Pi Zero](http://blog.initialstate.com/tutorial-review-enviro-phat-for-raspberry-pi/) we came up with an equation to account for the CPU temperature affecting a hat's temperature reading. We just need the CPU temperature and a scaling factor to calculate the calibrated temperature:

```
temp_calibrated = temp - ((cpu_temp - temp)/FACTOR)
```

We can find the factor by recording the actual temperature and solving for it.

In order to find the actual temperature in the room, we need a different temperature sensor setup. Using a DHT22 sensor ([setup instructions here](https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/software-install-updated) and script [here](https://github.com/initialstate/wunderground-sensehat/blob/master/ActualTemp.py)), we can record and visualize both temperatures simultaneously:

<img width="100%" src="https://cloud.githubusercontent.com/assets/10930201/17868117/0e0b6338-6873-11e6-99a6-bfa2987aa723.png">

The result reveals that the Sense HAT's reading is off by 5-6 degrees Fahrenheit pretty consistently.

Adding the CPU temperature into the mix ([with this script](https://github.com/initialstate/wunderground-sensehat/blob/master/CPUTemp.py)), first off shows that it is extremely hot, and second off reveals a sort of wave that the Sense HAT measurement mimics.

<img width="100%" src="https://cloud.githubusercontent.com/assets/10930201/17869590/9994e856-6879-11e6-9d9e-720133b99db6.png">

After recording for about 24 hours, I solved for the factor using six different readings at six different points in time. Averaging the factor values gave a final factor value of 5.466.

Applying the equation ```temp_calibrated = temp - ((cpu_temp - temp)/5.466)```, the calibrated temperature came to within one degree of the actual temperature reading:

<img width="100%" src="https://cloud.githubusercontent.com/assets/10930201/17869811/8b2a5296-687a-11e6-965e-60d849421ae9.png">

You can run this calibration correction on the Pi itself, inside of the wunderground_sensehat.py script. 

[<< Part 3: Hyper-Local Weather Dashboard](Part-3.-Hyper-Local-Weather-Dashboard) - [Part 4: (Bonus) Add a Map to Your Dashboard >>](Part-4.-Add-a-Map-to-Your-Dashboard)