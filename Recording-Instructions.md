Viper has a RECORD mode that allows for received instructions to be recorded in JSON log files. To enable this functionality, change boolean `RECORD` in `viper.pde` to true. The instructions that are received will be in the `logs/` directory and following this convention:

```
logs/
  A34SK/
    messages.json
  GH78L/
    messages.json
  master/
    messages.json
```
where `A34SK` and `GH78L` are the device IDs connected in that session and `master` are the master instructions carried out by each channel.

**Note:** These files although having the json extension are *not* valid JSON and thus cannot be replayed in the Viper test mode. To convert these into valid JSON, follow these steps below:

* add comma after each JSON record
* wrap entire set of messages with opening and ending square bracket, i.e. `[` should be the first character of the file and `]` should be the last