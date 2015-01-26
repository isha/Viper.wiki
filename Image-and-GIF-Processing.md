##### Table of Contents
[Blur](#blur)  
[Gray](#gray)  
[Invert](#invert)  
[Posterize](#posterize)  
[Erode](#erode)  
[Dilate](#dilate)  
[Threshold](#threshold)  
[Transparency](#transparency)  
[setTransparency](#setTransparency)  
[Brightness](#brightness)  
[setBrightness](#setBrightness)  
[Hue](#hue)  
[setRed](#setRed)  
[setGreen](#setGreen)  
[setBlue](#setBlue)  
[rotate](#rotate)   
[reset](#reset)   

---
<a name="blur"/>
### Blur
Blur the image to a specified degree.
The effect is applied immediately.  
![](https://cloud.githubusercontent.com/assets/3201506/5114691/ed3cc886-6fef-11e4-9da7-5af1911fbe50.jpg)  
  
Special Parameters:  
* `blur`: An integer value between 1 and 5. Higher values indicate more blur.  If values outside this range are input as a parameter, they are automatically constrained to be within the proper range. 

Usage:  
```
{
  "deviceId": "1",
  "id": 0,
  "method": "update",
  "blur": 4
},
```
---

<a name="gray"/>
### Gray
Remove all colour from a picture and instead, display it in grayscale. 
The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5114890/a78b4806-6ff1-11e4-9fb8-591a9f51ca30.jpg)
  
Special Parameters:
* `gray`: The actual value of this key is not used.

Usage: 
```
{
"deviceId": "1",
"id": 0
"method": "update",
"gray": 0,
},
```
--- 

<a name="invert"/>
### Invert 
Invert all the colours in an image
The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5114891/a98dbcec-6ff1-11e4-8458-8c4397c75a94.jpg)

Special Parameters:
* `invert`: The actual value of this key is not used.

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"invert": 0,
},
```
---

<a name="posterize"/>
### Posterize
Limit the amount of colours in a picture to the specified number.
The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5114893/ab8a5a50-6ff1-11e4-896a-9879cba0559c.jpg)
  
Special Parameters:
* `posterize`: An integer value between 2 and 255. Lower values produce more extreme results. Any values input outside of this range are automatically constrained to be within the valid range.

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"posterize": 4,
},
```
---

<a name="erode"/>
### Erode
Reduce the amount of light areas in the image.
The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5114895/ad7b0f1c-6ff1-11e4-984e-c46facd88c2f.jpg)
  
Special Parameters:
* `erode`: The actual value of this key is not used.

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"erode": 0,
},
```
---

<a name="dilate"/>
### Dilate 
Reduce the amount of dark areas in the image.
The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5114897/af739ab4-6ff1-11e4-9b90-58e5da5d13a1.jpg)
  
Special Parameters:
* `dilate`: The actual value of this key is not used.

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"dilate": 0,
},
```
---

<a name="threshold"/>
### Threshold
Convert each pixel in the image to black or white depending if they are above or below a certain threshold value.
The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5114899/b0a4de0c-6ff1-11e4-8186-f8177a2caae5.jpg)
  
Special Parameters:
* `threshold`: A decimal value between 0.0, corresponding to white, and 1.0, corresponding to black. Any values input outside this range are automatically constrained to be within the valid range.

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"threshold": 0.5,
},
```
---

<a name="transparency"/>
### Transparency 
Adjust the degree of transparency of the image, relative to its current transparency.
The complete effect occurs over a specified amount of time with a specified amount of effect updates. 
In addition, this effect only works on png's and gif's. (jpg/jpegs do not have alpha channels) 
  
![](https://cloud.githubusercontent.com/assets/3201506/5115981/95ac46b8-6ffa-11e4-871f-b17d396de6db.gif)

Special Parameters:
* `transparency`: The magnitude of change that will be applied to the transparency, relative to the current transparency value. Positive values indicate increased opacity and negative values indicate increased transparency. (For example - if a value of -30 is sent, the image will become 30 units more transparent compared to the current value.) Any value can be sent as this parameter, but the final adjusted transparency value is constrained within 1-255, with 1 being almost completely transparent, and 255 being fully opaque.
* `totaltime`: How long the effect should take to apply, in milliseconds. 
* `numupdates`: How many individual effect updates should be applied over the total time, specified above. More updates make the transition smoother, but can slow down overall performance. This parameter must be at least 1 for an effect to be applied. In addition, this value CANNOT be larger than the magnitude of transparency change (the first parameter described above)

Note: Transition performance is dependent on machine, so use a lower rate of updates (less updates over a longer period of time) for better performance.

Usage:
```
{
"deviceId": "1",
"method": "update",
"id": 0,
"transparency": -150,
"totaltime": 1000,
"numupdates": 10
}
```
---
<a name="setTransparency"/>
### setTransparency 
Adjust the degree of transparency of the image. Differs from the normal "transparency" function because it is absolute, and NOT relative to its current transparency. The effect is applied immediately. In addition, this effect only works on png's and gif's. (jpg/jpegs do not have alpha channels) 
  
![](https://cloud.githubusercontent.com/assets/3201506/5115250/3a4a4bc2-6ff4-11e4-95f9-8da0bb88bd8d.jpg)

Special Parameters:
* `setTransparency`: The transparency value of the whole image, between 1 and 255. 1 indicates an almost completely transparent image and 255 indicates a completely opaque image.

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"setTransparency": 50
},
```

---
<a name="brightness"/>
### Brightness 
Adjust the brightness of the image, relative to its current colour values.
The complete effect occurs over a specified amount of time with a specified amount of effect updates.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5116372/1666741a-6ffe-11e4-8c6e-5f84753a6248.gif)

Special Parameters:
* `brightness`: The magnitude of change that will be applied to the brightness. Each colour value (Red, Green, and Blue) for every pixel in the image is incremented (or decremented) by the number specified in this parameter. Positive values indicate increased brightness and negative values indicate increased darkness. Any integer value can be input, but the resultant RGB values are constrained between 0 and 255. 
* `totaltime`: How long the effect should take to apply, in milliseconds. 
* `numupdates`: How many individual effect updates should be applied over the total time, specified above. More updates make the transition smoother, but can slow down overall performance. This parameter must be at least 1 for an effect to be applied. In addition, this value CANNOT be larger than the magnitude of brightness change (the first parameter described above)

Note: Transition performance is dependent on machine, so use a lower rate of updates (less updates over a longer period of time) for better performance.

Usage:
```
{
"deviceId": "1",
"method": "update",
"id": 0,
"brightness": 100,
"totaltime": 1000,
"numupdates": 10
}
```
---
<a name="setBrightness"/>
### setBrightness
Adjust the brightness of the image. Differs from the normal "brightness" function because the resulting brightness is always relative to the original image (instead of its current state). The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5115254/3c402e1a-6ff4-11e4-8492-91849bb81f57.jpg)
  
Special Parameters:
* `setBrightness`: The degree of brightness relative to the original image. 

Usage:
```
{
"deviceId": "1",
"id": 0
"method": "update",
"setBrightness": 100,
},
```

---

<a name="hue"/>
### Hue 
Adjust the Red/Green/Blue values of the image, relative to its current colour values.
The complete effect occurs over a specified amount of time with a specified amount of effect updates.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5116373/1839ef42-6ffe-11e4-84d3-97aed0184e67.gif)

Special Parameters:
* `hue`: The actual value of this key is not used.
* `red` / `green` / `blue`: The magnitude of change that will be applied to that particular colour. The corresponding colour value for every pixel in the image is incremented (or decremented) by the number specified in this parameter. Positive values indicate increased colour intensity and negative values indicate decreased colour intensity. Any integer value can be input, but the resultant RGB values are constrained between 0 and 255. 
* `totaltime`: How long the effect should take to apply, in milliseconds. 
* `numupdates`: How many individual effect updates should be applied over the total time, specified above. More updates make the transition smoother, but can slow down overall performance. This parameter must be at least 1 for an effect to be applied. In addition, this value CANNOT be larger than the magnitude of hue change (the first parameters described above)

Note: Transition performance is dependent on machine, so use a lower rate of updates (less updates over a longer period of time) for better performance.

Usage:
```
{
"deviceId": "1",
"method": "update",
"id": 0,
"hue": 0,
"red": 100,
"green": -50,
"blue": 100,
"totaltime": 1000,
"numupdates": 10
}
```
--- 
<a name="setRed"/>
### setRed
Adjust the intensity of red in the image. The resulting red values are always relative to the original image (instead of its current state). The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5115256/3dc445f0-6ff4-11e4-83ab-46584aecb447.jpg)

Special Parameters:
* `setRed`: The degree of intensity of red colour relative to the original image. Values can be positive (more red) or negative (less red), and can range from -255 to 255. Values are automatically constrained within the possible range of RGB values.

Usage:
```
{
 "deviceId": "1",
 "id": 0
 "method": "update",
 "setRed": 100
},
```
---
<a name="setGreen"/>
### setGreen
Adjust the intensity of green in the image. The resulting green values are always relative to the original image (instead of its current state). The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5115258/3f6232be-6ff4-11e4-85b9-f12ae3033325.jpg)
  
Special Parameters:
* `setGreen`: The degree of intensity of green colour relative to the original image. Values can be positive (more red) or negative (less green), and can range from -255 to 255. Values are automatically constrained within the possible range of RGB values.

Usage:
```
{
 "deviceId": "1",
 "id": 0
 "method": "update",
 "setGreen": 100
},
```
---
<a name="setBlue"/>
### setBlue
Adjust the intensity of red in the image. The resulting red values are always relative to the original image (instead of its current state). The effect is applied immediately.  
  
![](https://cloud.githubusercontent.com/assets/3201506/5115260/40761c56-6ff4-11e4-9498-9bee12b57fec.jpg)
  
Special Parameters:
* `setBlue`: The degree of intensity of red colour relative to the original image. Values can be positive (more blue) or negative (less blue), and can range from -255 to 255. Values are automatically constrained within the possible range of RGB values.

Usage:
```
{
 "deviceId": "1",
 "id": 0
 "method": "update",
 "setBlue": 100
},
```
---

<a name="rotate"/>
### rotate
Rotate the image a specified amount of degrees, relative to the original image. This effect is applied immediately. **NOTE: This effect only applies to still images and not GIFs.
  
Special Parameters:
* `rotate`: The number of degrees to rotate the image. Positive values rotate the image clockwise, and negative values rotate the image counterclockwise.

Usage:
```
{
 "deviceId": "1",
 "id": 0
 "method": "update",
 "rotate": 130
},
```
---


<a name="reset"/>
### Reset
Reset effects on the image. This will reset any blurring, hue, posterize on the image. Size is preserved.

**Note:** This isn't working yet on animated gifs. Also this is untested. Use at your own risk.

Special Parameters:
* `reset`: The actual value of this key is not used.
Usage:
```
{
 "deviceId": "1",
 "id": 0
 "method": "update",
 "reset": 1
},
```
---