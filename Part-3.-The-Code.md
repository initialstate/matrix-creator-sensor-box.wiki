With the Initial State SDK installed and verified, we can now stream readings from the Matrix's sensors! The code that we're going to use can be found in the file [matrix_sensors.js](https://github.com/initialstate/matrix-creator-sensor-box/blob/master/matrix_sensors.js) - I'll go over it a little bit here.

The first thing you need to be sure to do is _put the matrix_sensors.js file in the same directory as the other test scripts we ran earlier_.

If you're in the Pi's main directory, you should be able to get to the js_test directory with ```cd matrix-creator-malos/src/js_test```.

If you're copy-pasting from the file here, create the new file on your Pi with ```nano matrix-sensors.js```.

Our script begins with all of the modules we need to include. Each sensor has a specific port number (seen when we first ran MALOS). The "creator_ip" on line 14 doesn't need to be changed unless you're accessing the Creator from another host and not from the Raspberry itself (SSH is still the Pi itself).

Make sure to put your Initial State access key on line 25!

```javascript
// Adapted from the Matrix-Creator-Malos repo

// We connect to the creator with IP and port
// The IP is the Pi's local IP
// By default, MALOS has its 0MQ ports open to the world

// Every device is identified by a base port. Then the mapping works
// as follows:
// BasePort     => Configuration port. Used to config the device.
// BasePort + 1 => Keepalive port. Send pings to this port.
// BasePort + 2 => Error port. Receive errros from device.
// BasePort + 3 => Data port. Receive data from device.

var creator_ip = '127.0.0.1'
var creator_humidity_base_port = 20013 + 4 // port for Humidity driver.
var creator_pressure_base_port = 20013 + (4 * 3) // port for Pressure driver.
var creator_uv_base_port = 20013 + (4 * 4) // port for UV driver.
var creator_imu_base_port = 20013

var protoBuf = require("protobufjs")

// Initial State SDK
var IS = require('initial-state');
// Be sure to put your unique Access Key below
var bucket = IS.bucket('Matrix Sensor Readings', 'Your_Access_Key_Here');

// Parse proto file
var protoBuilder = protoBuf.loadProtoFile('../../protocol-buffers/malos/driver.proto')
// Parse matrix_malos package (namespace).
var matrixMalosBuilder = protoBuilder.build("matrix_malos")

var zmq = require('zmq')
```

Lines 35-68 handle any error messages returned by the sensor ports. Lines 71-121 configure each of the sensor-specific drivers. This is where you can change the time between sensor reads (delay_between_updates). It's set to 5 minutes currently.

Lines 124-180 handle updating each sensor reading. This section is where we both print to the command line and stream the data readings. Each bucket.push() message streams a different signal. Lines 183-220 deal with pinging the driver.

That's all there is to it! Run the script with ```node matrix_sensors.js``` and watch your data pop up in Initial State!

##Starting the Script on Boot
If you'd like your sensor readings to start anytime the Pi boots up (like if it lost power for some reason), the best tool is called [crontab](http://www.adminschoice.com/crontab-quick-reference). It comes installed on the Pi, so we can just use it immediately.

Before you start crontab, however, _make sure you uncomment lines 15-22 inside of matrix_sensors.js_. Just delete the "//" before each line. This section tells our script to wait 1 minute before trying to do anything. It's a crude but easy way to get around the time it takes for the Pi to connect to the internet and start MALOS.

Now start crontab:
```
sudo crontab -e
```
You may be prompted to choose a text editor. Just press enter for the default (nano). Now scroll down past all of the comments to the bottom of the file. Here we are going to tell it that we want matrix_sensors.js to run at boot:
```
@reboot node /home/pi/matrix-creator-malos/src/js_test/matrix_sensors.js &
```
Change the file path if your Matrix directory isn't in the Pi's home directory. Now just save the edited file with Ctl-x, y and reboot your Pi to see if it worked!

[<< Part 3: Initial State](Part-3.-Initial-State) - [Part 4: Your Personal Dashboard >>](Part-4.-Your-Personal-Dashboard)