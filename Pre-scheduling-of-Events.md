Messages can tell Viper, how long to "sleep" after executing this instruction. (Sleep in quotes as the thread isn't really sleeping, it will just not process the next instruction on the queue until the specified amount of time has passed). This can be helpful if running a test file or playing a recording (see [[Recording Instructions]]) as it will process instructions at pre-determined times.

Usage:

The instruction below will make that channel wait for 3 seconds after this instruction is processed and then execute the next one on the queue.

```
  {
    "deviceId": "1",
    "method": "update",
    "id": 3,
    "speed": 0.5,
    "text": "Device 1: Slowing background video",
    "textPosX": 10,
    "textPosY": 550,
    "sleep": 3000,
  },
```