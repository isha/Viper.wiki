Viper will only recognize messages from its registered devices list.

In Viper repository, there is a file called registeredDevices.txt which can control which devices can connect.

Example registeredDevices.txt:

    rimeDevice1
    rimeDevice2
    rimeSPECIAL

Each line will determine the ID of the registered device.  The ID of the device is arbitrary, and could be in any string format.

NOTE: Each line will create one channel for itself (as one device can only control its own channel outside of master commands).  Currently, it is not advisable to create more than 5 channels (meaning more than 5 devices) as Viper will start to noticeably lag.