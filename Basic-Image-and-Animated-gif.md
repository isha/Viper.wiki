##### Table of Contents
[Creating Images](#creatingimg)  
[Creating Animated gifs](#creatinggif)  
[Moving](#moving)  
[Scaling](#scaling)   
[Resizing](#resizing)    
[Removing](#removing)

---
<a name="creatingimg"/>
### Creating Images

Images can be created by sending `"method": "create"` in your message along with the filename in the `"image"` key and initial `posX` and `posY`. An integer ID is also required. After the create message, any subsequent messages affecting that image will use this ID. 

Sample message:
```
  {
    "deviceId": "21",
    "method": "create",
    "posX": 500,
    "posY": 500,
    "image": "fish1.png",
    "id": 0
  },
```

**Note:** These IDs are hashed onto the deviceId. Since each deviceId will be unique, devices can use the same IDs (i.e. both devices A and B can use ID #45 to refer to different things).

---
<a name="creatinggif"/>
### Creating Animated gifs

Animated gifs can be created using the exact same kind of message as described above. However, if the filename ends with `.gif` it will automatically be created as an animated gif.

Sample message:
```
  {
    "deviceId": "99",
    "method": "create",
    "posX": 20,
    "posY": 135,
    "image": "shark.gif",
    "id": 0
  },
```

---
<a name="moving"/>
### Moving

Images and Animated gifs can be moved around on the screen. The message to do the same needs the following parameters:
* `id`: which image or gif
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
<a name="scaling"/>
### Scaling

Images and gifs can be scaled in size. The parameter to be passed for scaling is:
* `scale`: this is the percentage by which the image of gif must be scaled. **Note** that this is a draw time operation and will not affect the actual width and height. Any subsequent draws of this image or gif will use this scale (until its changed in a later message).

Sample message:
```
  {
    "deviceId": "99",
    "method": "update",
    "id": 0,
    "scale": 200
  },
```

The above message will now draw the image with id 0 double its size (i.e. 200%).

---
<a name="resizing"/>
### Resizing

Images and gifs can be resized to specific dimensions. The parameters to be passed for resizing are:
* `width`: this is the new width in pixels 
* `height`: this is the new height in pixels 

**Note** that this is a draw time operation and will not affect the actual width and height. Any subsequent draws of this image or gif will use this size (until its changed in a later message). This is done for performance reasons. Actually resizing the image is a cpu-expensive operation.

Sample message:
```
  {
    "deviceId": "99",
    "method": "update",
    "id": 0,
    "width": 200,
    "height": 200
  },
```

---
<a name="removing"/>
### Removing

Images and gifs can be removed using the following king of message:

Sample message:
```
  {
    "deviceId": "99",
    "method": "delete",
    "id": 0
  },
```
