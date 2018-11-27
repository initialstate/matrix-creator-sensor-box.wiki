We want to stream all of our weather data to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device. So, we will use Initial State.

### Step 1: Register for Initial State Account
Go to [https://api.init.st/auth/#/register/](https://api.init.st/auth/#/register/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Matrix%20Creator%20Sensor%20Box%20-%20%5BSU%5D%20-%20sign%20up) and create a new account.

### Step 2: Install the ISStreamer
Install the [Initial State SDK for NodeJS](https://github.com/initialstate/node-initial-state) onto your Raspberry Pi:

At a command prompt (don’t forget to SSH into your Pi first), run the following command:

```
cd /home/pi/matrix-creator-malos/src/js_test
sudo npm install initial-state
```

### Step 3: Creating a Test Script
To test the streamer, create a test file:
```
nano stream_test.js
```
And copy-paste the following (also found [here](https://github.com/initialstate/matrix-creator-sensor-box/blob/master/stream_test.js)):
```
var IS = require('initial-state');
var bucket = IS.bucket('NodeJS SDK Example', 'YOUR_ACCESS_KEY_GOES_HERE');

// Push event to initial state
bucket.push('Demo State', 'active');

setTimeout(function () {

    // Push another event
    bucket.push('Demo State', 'inactive');

}, 1000);
```
Save the script with Ctl-x, y.

Before we can run this script, however, we need to add a unique **Access Key** to the second line.

### Step 4: Access Keys
On line 2, you will see a line that starts with `var bucket = IS.bucket(...`. This lines creates a new data bucket named “NodeJS SDK Example” and is associated with your account. This association happens because of the second parameter on that same line. Your Initial State account access key is a long series of letters and numbers. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find your access key at the bottom of the page under “Streaming Access Keys”.

![Access Keys](https://github.com/InitialState/beerfridge/wiki/img/access-keys.png)

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

### Step 5: Run the Example
Run the test script to make sure we can create a data stream to your Initial State account. Run the following:

```
node stream_test.js
```

### Step 6: Profit
Go back to your Initial State account in your web browser. A new data bucket called “NodeJS SDK Example” should have shown up on the left in your log shelf (you may have to refresh the page). Click on this bucket and then click on the Tiles icon to view the test data.

<img alt="screen shot 2016-12-06 at 4 01 51 pm" src="https://cloud.githubusercontent.com/assets/10930201/20945599/87043e7e-bbcd-11e6-9450-f7c523a5492f.png">

You are now ready to start streaming real data from the Matrix!

[<< Part 3: Streaming](Part-3.-Streaming) - [Part 3: The Code >>](Part-3.-The-Code)