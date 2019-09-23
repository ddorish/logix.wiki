Welcome to the logix wiki!

Here are some short explanations what to do, and where to start

# What is logix  
logix is meant to be an "OS" like to maintain your ESP8266. It tries to perform under the hood all the tasks you'd be copy-pasting from one project to another.

They all need to login to your WiFi and MQTT, to sync states with the server, and report occasionally about different reading.

With Logix you can either write python code to implement your logic, or use the pre-defined "handlers" to perform standard operations.

# How to install
Logix requires upython (micro-python) to run, and contains only several .py files.
Currently developed using `esp8266-20190529-v1.11.bin` image.
If you install from scratch, you should burn that image (or a newer one??), enable webREPL (recommended), and then deploy the files, preferably using REPL (=The same USB cable you used to flash the python on)
I might provide images for some chips that already contain a simple MQTT switch, which is a shortcut.

I currently use pycharm (edu) with upython plugin for development and deployment. Still not sure how to deploy multiple files in a single click, but this project doesn't have too many.


# How to write for logix
You should mainly care about the config.conf, secrects.conf and logix.py. 
All the rest are framework files.

## The *.conf files:
config.conf and secrets.conf are plain text config files, with a straight forward syntax. There is no actual difference between them, and the separation was to allow people easy filtering for what they can share.

## The logix.py file (Simple mode):

`logix.py` file, at the bare minimum should import objects from handlers, and instanciate them, e.g.:  

`from handlers import *  `  
`DigitalOutput(api.PinOut.D5, 'bed_light_cmd', 'bed_light_get')`  


Then, the `bed_light_*` strings should be defined in the `config.conf` file like so:  

`device bedroom  ### Will replace $DEVICE everywhere  `  
`bed_light_cmd /$DEVICE/light/cmd  `  
`bed_light_get /$DEVICE/light/get  `  


And finally, one could use the following hass.io `configuration.yaml` section:  

`light:`  
  `- platform: mqtt`  
    `  name: "Bedroom Light"`  
    `  command_topic: "/bedroom/light/cmd"`  
    `  state_topic: "/bedroom/light/get"`  
    `  payload_on: "1"`  
    `  payload_off: "0"`  
    `  optimistic: false`  
  



provide a `loop(curr_time_ms)` function


