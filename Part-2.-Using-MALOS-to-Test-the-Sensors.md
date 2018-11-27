The Matrix Creator creators (haha) have put together a very helpful Github repo containing all sorts of JavaScript examples for interfacing with the Matrix. Getting all of these files onto the Pi is super easy using [git](https://en.wikipedia.org/wiki/Git):
```
git clone https://github.com/matrix-io/matrix-creator-malos.git && cd matrix-creator-malos
git submodule init && git submodule update
cd src/js_test
```
That last command changes your current working directory to js_test, which is where all of the example files can be found. _Inside of this directory_, you need to install the protobufjs and zmq npm packages:
```
sudo npm install protobufjs
sudo npm install zmq
```
Once that's all done, try reading from a sensor or two!

> Note: If the commands below only return values of 0, you just need to reprogram the MCU by running ```sudo /usr/share/admobilize/matrix-creator/sam3-program.bash```

### UV Sensor
Running ```node test_uv.js``` returns the UV index (from 0 to 11) and the OMS risk level:
```
Sending pings every 5 seconds
{ uv_index: 0.0013386880746111274, oms_risk: 'Low' }
```
### Humidity Sensor
Running ```node test_humidity.js``` returns the Humidity (%), Temperature (C, calibrated), Raw Temperature (C), and whether or not the temperature has been calibrated (defaults to True):
```
Sending pings every 5 seconds
{ humidity: 30.786087036132812,
  temperature: 21.46514129638672,
  temperature_raw: 38.12745666503906,
  temperature_is_calibrated: true }
```
### Inertial Measurement Unit (IMU)
Running ```node test_imu.js``` returns the Roll, Pitch, and Yaw (degrees) of the Matrix/Pi:
```
Sending pings every 5 seconds
{ yaw: -175.9388885498047,
  pitch: -0.8053025603294373,
  roll: -5.632237911224365 }
```
> Note: Acceleration and gyro reading seem to have been added - I'm not sure if they work yet.

### Pressure Sensor
Running ```node test_pressure.js``` returns Pressure (Pa), Altitude (m), and Temperature (C, different from the Humidity sensor's measurement):
```
Sending pings every 5 seconds
{ pressure: 99557.5, altitude: 147.875, temperature: 35.0625 }
```

Now what to do with this data? How about we send it to a dashboard!

[<< Part 2: Sensor Time](Part-2.-Sensor-Time) - [Part 3: Streaming >>](Part-3.-Streaming)