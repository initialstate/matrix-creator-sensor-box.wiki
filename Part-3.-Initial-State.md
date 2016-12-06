We want to stream all of our weather data to a cloud service and have that service turn our data into a nice dashboard that we can access from our laptop or mobile device. So, we will use Initial State.

###Step 1: Register for Initial State Account
Go to [https://app.initialstate.com/#/register/](https://app.initialstate.com/#/register/) and create a new account.

###Step 2: Install the ISStreamer
Install the [Initial State SDK for NodeJS](https://github.com/initialstate/node-initial-state) onto your Raspberry Pi:

At a command prompt (don’t forget to SSH into your Pi first), run the following command:

```
cd /home/pi/matrix-creator-malos/src/js_test
sudo npm install initial-state
```

###Step 3: Testing the Streamer


###Step 4: Access Keys
Let’s take a look at the example script that was created.



```
$ nano is_example.py
```

On line 15, you will see a line that starts with `streamer = Streamer(bucket_ ...`. This lines creates a new data bucket named “Python Stream Example” and is associated with your account. This association happens because of the `access_key=”...”` parameter on that same line. That long series of letters and numbers is your Initial State account access key. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find that same access key at the bottom of the page under “Streaming Access Keys”.

![Access Keys](https://github.com/InitialState/beerfridge/wiki/img/access-keys.png)

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

###Step 5: Run the Example
Run the test script to make sure we can create a data stream to your Initial State account. Run the following:

```
$ python is_example.py
```

###Step 6: Profit
Go back to your Initial State account in your web browser. A new data bucket called “Python Stream Example” should have shown up on the left in your log shelf (you may have to refresh the page). Click on this bucket and then click on the Waves icon to view the test data.

![Example Stream Screenshot](https://github.com/InitialState/beerfridge/wiki/img/example-stream.png)

You will want to step through the Waves tutorial to familiarize yourself with how to use this data visualization tool. Next, view the data in Tiles to see this same data in dashboard form. 

![Example Stream Screenshot](https://github.com/InitialState/beerfridge/wiki/img/example-stream-tiles.png)

You are now ready to start streaming real data from Wunderground and more.

[<< Part 1: How to Use the Wunderground API](Part-1.-How-to-Use-the-Wunderground-API) - [Part 1: A Wunderground Dashboard >>](Part-1.-A-Wunderground-Dashboard)