In order for RIME to request for a complete list of filenames of image and video files accessible to Viper, a special OSC message must be sent to Viper.  Below is a sample message that is required:

```
    addrpattern: /rime
    typetag: ssss

    [0] deviceId
    [1] qwertyuiop
    [2] method
    [3] datalist
```

In this message, the required parts are:
* addrpattern of "/rime"
* the keyword `deviceId` as first parameter
* a valid deviceId (matching in registeredDevices.txt) as second parameter
* the keyword `datalist` as fourth parameter

Once the request message is received, Viper will send a response OSC message back to the IP address and port that sent the message (after 0.5s of delay) with addrpattern of "/viper" and all filenames (with comma at the end) as string parameter. Below is a sample response message:

```
    addrpattern: /viper
    typetag: ssssss

    [0] fish1.jpg,
    [1] fish2.png,
    [2] fish3.gif,
    [3] fishmoving.mp4,
    [4] water/ocean.png,
    [5] water/darkblue.mp4,
```