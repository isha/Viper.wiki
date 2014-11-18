Background image or animated gif or video can be set via any channel. These media will get scaled to the pre determined aspect ratio (set in the Viper code).

The background for the current performance session can be set using the following message:

```
  {
    "deviceId": "1",
    "method": "create",
    "background": 0,
    "image": "demo/Blue.png",
    "id": 0
  }
```

or to set a background video:

```
  {
    "deviceId": "1",
    "method": "create",
    "background": 0,
    "video": "undersea-jelly-fish.mp4",
    "id": 3
  }
``` 

This image or video allows for the same effects and functionality offered to other images and videos. See [[Image and Gif Processing]] and [[Video Effects]].

**Note:** Only *one* background image or gif or video is kept track of for speed reasons. As soon as another background create message is sent, the older background is not updated or kept around.