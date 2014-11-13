##### Table of Contents
[Creating Videos](#createvid)  
[Moving](#moving)  
[Removing](#removing)  


---
<a name="createvid"/>
### Creating Videos

Videos can be created by sending `"method": "create"` in your message along with the filename in the `"video"` key and initial `posX` and `posY`. An integer ID is also required. After the create message, any subsequent messages affecting that video will use this ID. 

Sample message:
```
  {
    "deviceId": "21",
    "method": "create",
    "posX": 500,
    "posY": 500,
    "video": "goldfish.mp4",
    "id": 0
  },
```

**Note:** These IDs are hashed onto the deviceId. Since each deviceId will be unique, devices can use the same IDs (i.e. both devices A and B can use ID #45 to refer to different things).

---
<a name="moving"/>
### Moving

Videos can be moved around on the screen. The message to do the same needs the following parameters:
* `id`: which video
* `method`: this key will be `update` for this operation
* `easing`: how much to slow down when approaching `endX` and `endY`
* `endX`/`endY`: target coordinates

Sample message:
```
  {
    "deviceId": "21",
    "id": 0,
    "method": "update",
    "easing": 0.05,
    "endX": 1000,
    "endY": 80
  },
```

---
<a name="removing"/>
### Removing

Videos can be removed using the following king of message:

Sample message:
```
  {
    "deviceId": "99",
    "method": "delete",
    "id": 0
  },
```

