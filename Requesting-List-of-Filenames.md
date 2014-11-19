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