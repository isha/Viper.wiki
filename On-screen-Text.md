Viper has some very basic support to show some text on-screen. **Note** that this support is minimal and doesn't allow for size, font or fill color. 

Usage:

* Message to print text on-screen:
```
  {
    "deviceId": "2",
    "text": "Device 2: Ship is on-screen",
    "textPosX": 10,
    "textPosY": 560
  },
```

* Text message sent along with another instructions:
```
  {
    "deviceId": "2",
    "method": "update",
    "endX": 500,
    "endY": 200,
    "easing": 0.01,
    "id": 0,
    "text": "Device 2: Moving ship",
    "textPosX": 10,
    "textPosY": 560
  },
```