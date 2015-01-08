When connecting to the Viper, a special OSC message could be sent to request an acknowledge message back.

```
    addrpattern: /rime
    typetag: ssss

    [0] deviceId
    [1] qwertyuiop
    [2] method
    [3] connect
```

In this message, the required parts are:
* addrpattern of "/rime"
* the keyword `deviceId` as first parameter
* a valid deviceId (matching in registeredDevices.txt) as second parameter
* the keyword `connect` as fourth parameter

Once the request message is received, Viper will send a response OSC message back to the IP address and port that sent the message (after 0.5s of delay) with addrpattern of "/viper" and all filenames (with comma at the end) as string parameter. Below is the response message:

```
    addrpattern: /viper
    typetag: ssssss

    [0] ,
    [1] ack
```