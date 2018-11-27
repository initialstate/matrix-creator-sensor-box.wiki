You may notice that your Matrix's temperature readings seem a bit high - that's because they are. The culprit is the heat generated from the Pi’s CPU heating up the air around the Matrix when it is sitting on top of the Pi.

The Humidity sensor claims to calibrate its raw temperature reading, but it does so off of a single number. Since the CPU temperature is affecting the reading, it will fluctuate, not remain constant. To make the temperature sensor useful, we need to either get the Matrix away from the Pi (which would eliminate the important benefit of being a compact solution) or try to calibrate the temperature sensor reading. The CPU is the primary cause of the parasitic heat affecting our temperature sensor, so we need to figure out the correlation. 

When reviewing the Enviro pHAT for the Pi Zero we came up with an equation to account for the CPU temperature affecting a hat's temperature reading. We just need the CPU temperature and a scaling factor to calculate the calibrated temperature:

```
temp_calibrated = temp - ((cpu_temp - temp)/FACTOR)
```

We can find the factor by recording the actual temperature and solving for it.

In order to find the actual temperature in the room, we need a different temperature sensor setup. Using a DHT22 sensor ([setup instructions here](https://learn.adafruit.com/dht-humidity-sensing-on-raspberry-pi-with-gdocs-logging/software-install-updated) and script [here](https://github.com/initialstate/matrix-creator-sensor-box/blob/master/actual_temp.py)), we can record and visualize both temperatures simultaneously:

<img width="1152" alt="screenshot5" src="https://cloud.githubusercontent.com/assets/10930201/20985138/c299b5f2-bc88-11e6-98b7-1ea4c030bf2f.png">

The result reveals that the Matrix's "calibrated" reading is off by 7-8 degrees Fahrenheit pretty consistently (the green line is the actual temperature).

Adding the CPU temperature into the mix (orange line) [with this script](https://github.com/initialstate/matrix-creator-sensor-box/blob/master/cpu_temp.py), first off shows that it is extremely hot, and second off reveals a sort of wave that the Matrix measurement mimics.

After recording for about 24 hours, I solved for the factor using six different readings at six different points in time. Averaging the factor values gave a final factor value of 0.8469.

Applying the equation ```temp_calibrated = temp - ((cpu_temp - temp)/0.8469)```, the new calibrated temperature (red line) came to within 1-3 degrees of the actual temperature reading:

<img width="100%" src="https://cloud.githubusercontent.com/assets/10930201/20986000/738f4752-bc8c-11e6-82ca-9e1d7c1b8310.png">

You can run this calibration correction on the Pi itself, _or_ you can apply it to the signal inside of your Initial State dashboard using [real-time expressions](https://support.initialstate.com/hc/en-us/articles/360002999932-Introduction-to-Real-Time-Expressions?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Matrix%20Creator%20Sensor%20Box%20-%20%5BFUS%5D%20-%20Expressions). My new signal, complete with calibration factor, looked like this: ```=convert([Temperature Raw],"c","f")-(([CPU Temperature]-convert([Temperature Raw],"c","f"))/0.8468835)```.

You'll notice that I also recorded the humidity for comparison. Aside from the initial difference of about 3%, the readings became almost identical after a few hours. So that reading seems reliable.

[<< Part 4: Your Personal Dashboard](Part-4.-Your-Personal-Dashboard)