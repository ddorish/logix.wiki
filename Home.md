Welcome to the logix wiki!

Here are some short explanations what to do, and where to start

# What is logix:  
logix is meant to be a micro-python based "OS" to maintain your ESP8266. It tries to perform under the hood all the annoying tasks you'd be copy-pasting from one project to another.

All nodes need to login to your WiFi and MQTT, to sync states with the server, and report occasionally about different readings.

With Logix you can either write python code to implement your logic, or use the pre-defined "handler" classes to perform standard operations.

* While the node runs, you can still access it and get the python console. You can change settings, reboot, etc.
* If the MQTT connection fails, after a predefined timeout, the callback `on_mqtt_disconnect` is activated, resetting all outputs (e.g. closing the irrigation).
* When connection is re-established, the switches will sync themselves to the saved state in the central machine (=MQTT server)  

# How to install
* Logix requires [upython](http://micropython.org/download) (micro-python) to run, and contains only several .py files.  
* Currently developed using `esp8266-20190529-v1.11.bin` image.  
* If you install from scratch:
* * Flash the python image (or a newer one??) using [esptool](https://github.com/espressif/esptool) or alike. 
* * [Recommended] enable webREPL. This enables remote python prompt and file exchange (https://github.com/micropython/micropython)
* *  Deploy the files (over USB or webREPL)
* * I found the pycharm + micro:bit plugin extremely useful: https://blog.jetbrains.com/pycharm/2018/01/micropython-plugin-for-pycharm/  
* I might provide images for some chips (e.g. Wemos D1-mini) that already contain a simple MQTT switch, which is a shorter way for beginners.  
* Once you're happy with the installation, you can read the flash and save as an image on your computer for backup or duplication of the node.  


# How to write for logix
You should mainly care about the `config.conf`, `secrects.conf` and `logix.py`.  
All the rest are framework files.

## The `*.conf` files:
`config.conf` and `secrets.conf` are plain text config files, with a straight forward syntax. There is no actual difference between them, and the separation was to allow people easy filtering for what they can share.
The file contains `key [space] value` in each line. Comments are allowed and begin with a triple hash `###`
(This is because MQTT can have valid patterns like `/topic/#`)

## The `logix.py` file (Simple mode):

`logix.py` file, at the bare minimum should import objects from handlers, and instanciate them, e.g.:  

`from handlers import *  `  
`DigitalOutput(api.PinOut.D5, 'light_set', 'light_get')`  

This is enough to create an MQTT switch on pin `D5`, which is off by default, reads commands and sends acks using the specified topic names.

Then, the `light_set` and `light_get` topic aliases are to be defined in the `config.conf` file like so:  

`device bed_light  ### Will replace $DEVICE everywhere  `  
`light_set /$DEVICE/light_set  `  
`light_get /$DEVICE/light_get  `  


And finally, one could use the following hass.io `configuration.yaml` section (but with proper spacing):  

`light:`  
  `- platform: mqtt`  
    `  name: "Bed Light"`  
    `  command_topic: "/bed_light/light_set"`  
    `  state_topic: "/bed_light/light_get"`  
    `  payload_on: "1"`  
    `  payload_off: "0"`  
    `  optimistic: false`  
  
Also, note that if you want another node to control your desk light, all you need to do is change the `device` name in the `config.conf` file.


## The `logix.py` file (Advanced mode):
If you want to perform anything less standard, you are free to write your own python code.
You can define any of the standard callbacks. Have a look at `logix_skeleton` to see all options, but here's a short explanation.
* `class Data:`
  It is advised to store persistent data using a class with static objects like so:  
`class Data:`  
`    some_var = 1`  

* `def init():` Anything that runs once at boot. Init all your persistent data here.
* `def loop(curr_time_ms):` Will be called periodically, with a minimal delay of 150mSec (See call to `schedule_run`)
* Other callbacks such as `on_wifi_connect` are quite self-explanatory (I hope)

### What to never do
Don't put the chip to sleep in your functions. You get the `curr_time_ms` so you can delay your code using a state-machine.  
Don't use the internal `machine.Timer` objects. Here also, build a state machine using the `curr_time_ms`.  

## How to work with Logix ?
*

