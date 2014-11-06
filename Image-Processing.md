As of the current version of Viper, the following image processing capabilities are included:
* Blur
* Gray
* Invert
* Posterize
* Erode
* Dilate
* Threshold
* Transparency
* Brightness
* Hue

---

**Blur** - Blur the image to a specified degree.

Special Parameters:  
* blur: An integer value between 1 and 10. Higher values indicate more blur.  

Usage:  
>      {
>        "deviceId": 2,
>        "id": 0,
>        "method": "update",
>        "blur": 6
>      },

---

**Gray** - Remove all colour from a picture and instead, display it in grayscale

Special Parameters:
* None. The "gray" parameter is not used. Just set it to 0.

Usage: 
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "gray": 0,
>     },

--- 

**Invert** - Invert all the colours in an image

Special Parameters:
* None. The "invert" parameter is not used. Just set it to 0.

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "invert": 0,
>     },

---

**Posterize** - Limit the amount of colours in a picture to the specified number.

Special Parameters:
* posterize: An integer value between 2 and 255. Lower values produce more extreme results.

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "posterize": 10,
>     },

---

**Erode** - Reduce the amount of light areas in the image.

Special Parameters:
* None. The "erode" parameter is not used. Just set it to 0.

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "erode": 0,
>     },

---

**Dilate** - Reduce the amount of dark areas in the image.

Special Parameters:
* None. The "erode" parameter is not used. Just set it to 0.

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "dilate": 0,
>     },

---

**Threshold** - Convert each pixel in the image to black or white depending if they are above or below a certain threshold value.

Special Parameters:
* threshold: a decimal value between 0.0, corresponding to black, and 1.0, corresponding to white.

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "threshold": 0.5,
>     },

---

**Transparency** - Set the degree of transparency of the image.

Special Parameters:
* transparency: a decimal value between 1 (almost completely transparent) and 255 (opaque)

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "transparency": 30,
>     },

---

**Brightness** - Set the brightness of picture.

Special Parameters:
* brightness: an integer value between -255 and 255. Negative values makes the image darker and positive values make the image brighter.

Usage:
>     {
>      "deviceId": 90,
>      "id": 0
>      "method": "update",
>      "brightness": -50,
>     },

---

**Hue** - Adjust the RGB values of a picture.

Special Parameters:
* adjustHue: The "adjustHue" parameter is not used. Just set it to 0.
* red/green/blue: Each of these parameters takes an integer value that increases the intensity of that colour if it is positive, and decreases it if it is negative. Numbers can range between -255 and 255, but each respective RGB value will be constrained between 0 and 255. 

Usage:
>     {
>       "deviceId": 90,
>       "id": 0
>       "method": "update",
>       "adjustHue": 0,
>       "red": 0,
>       "green": 50,
>       "blue": 10,
>     },

--- 