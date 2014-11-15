##### Table of Contents
[Playback Speed](#ps)  
[Reverse](#rev)  

---
<a name="ps"/>
### Playback Speed
Change the relative playback speed of the video.

Special Parameters:  
* `speed`: this parameters set the speed where 2.0 will play the movie twice as fast, 0.5 will play at half the speed

Usage:  
```
{
  "deviceId": "890",
  "id": 0,
  "method": "update",
  "speed": 3
},
```


---
<a name="rev"/>
### Reverse
Play the video in reverse

Special Parameters:  
* `reverse`: when this parameter is included, then video plays in reverse. Can be sent along with `speed` parameter to play video in reverse in a specific relative speed.

Usage:  
```
{
  "deviceId": "890",
  "id": 0,
  "method": "update",
  "reverse": 1,
  "speed": 3
},
```
---