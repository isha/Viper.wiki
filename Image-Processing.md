##### Table of Contents
[Blur](#blur)  
[Gray](#gray)  
[Invert](#invert)  
[Posterize](#posterize)  
[Erode](#erode)  
[Dilate](#dilate)  
[Threshold](#threshold)  
[Transparency](#transparency)  
[Brightness](#brightness)  
[Hue](#hue)  

---
<a name="blur"/>
### Blur
Blur the image to a specified degree.
The effect is applied immediately.

Special Parameters:  
* `blur`: An integer value between 1 and 10. Higher values indicate more blur.  

Usage:  
```
{
  "deviceId": "2",
  "id": 0,
  "method": "update",
  "blur": 6
},
```
---

<a name="gray"/>
### Gray
Remove all colour from a picture and instead, display it in grayscale. 
The effect is applied immediately.

Special Parameters:
* `gray`: The actual value of this key is not used.

Usage: 
```
{
"deviceId": "90",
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

Special Parameters:
* `invert`: The actual value of this key is not used.

Usage:
```
{
"deviceId": "90",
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

Special Parameters:
* `posterize`: An integer value between 2 and 255. Lower values produce more extreme results.

Usage:
```
{
"deviceId": "90",
"id": 0
"method": "update",
"posterize": 10,
},
```
---

<a name="erode"/>
### Erode
Reduce the amount of light areas in the image.
The effect is applied immediately.

Special Parameters:
* `erode`: The actual value of this key is not used.

Usage:
```
{
"deviceId": "90",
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

Special Parameters:
* `dilate`: The actual value of this key is not used.

Usage:
```
{
"deviceId": "90",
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

Special Parameters:
* `threshold`: a decimal value between 0.0, corresponding to black, and 1.0, corresponding to white.

Usage:
```
{
"deviceId": "90",
"id": 0
"method": "update",
"threshold": 0.5,
},
```
---

<a name="transparency"/>
### Transparency 
Set the degree of transparency of the image.
The complete effect occurs over a specified amount of time with a specified amount of updates (and therefore, update frequency). More updates make the transition smoother, but can slow down the overall performance.

Special Parameters:
* `transparency`: a decimal value between 1 (almost completely transparent) and 255 (opaque)

Usage:
```
{
"deviceId": "90",
"id": 0
"method": "update",
"transparency": 100,
"totalupdates": 3000
"numupdates": 30
},
```
---

<a name="brightness"/>
### Brightness 
Set the brightness of picture.
The complete effect occurs over a specified amount of time with a specified amount of updates (and therefore, update frequency). More updates make the transition smoother, but can slow down the overall performance.

Special Parameters:
* `brightness`: an integer value between -255 and 255. Negative values makes the image darker and positive values make the image brighter.

Usage:
```
{
"deviceId": "90",
"id": 0
"method": "update",
"brightness": -50,
"totalupdates": 3000
"numupdates": 30
},
```
---

<a name="hue"/>
### Hue 
Adjust the RGB values of a picture.
The complete effect occurs over a specified amount of time with a specified amount of updates (and therefore, update frequency). More updates make the transition smoother, but can slow down the overall performance.

Special Parameters:
* `hue`: The actual value of this key is not used.
* `red` / `green` / `blue`: Each of these parameters takes an integer value that increases the intensity of that colour if it is positive, and decreases it if it is negative. Numbers can range between -255 and 255, but each respective RGB value will be constrained between 0 and 255. 

Usage:
```
{
 "deviceId": "90",
 "id": 0
 "method": "update",
 "hue": 0,
 "red": 0,
 "green": 50,
 "blue": 10,
"totalupdates": 3000
"numupdates": 30
},
```
--- 
