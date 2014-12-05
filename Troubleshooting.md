##### Table of Contents
[Invalid ID](#invalidid)  
[File does not exist](#fileexist)  
[Device ID issues](#deviceid)  
[Lagging / Performance Issues](#perf)   
[Effects not showing up on image](#gifeffect)   
[Images / Gifs / Videos not showing up](#notshowing)      
[Other](#other)  

---
<a name="invalidid"/>
### Invalid ID

Error messages like `[error] Invalid ID: 345` are received when:
* Wrong ID or deviceId provided. Since IDs are hashed on deviceIds, providing one or the other incorrect value may result in Viper not finding the correct object
* Creating that object had previously failed. If creating an image failed earlier, then subsequent messages pertaining to that ID will not succeed

---
<a name="fileexist"/>
### File does not exist

Error messages like `[error] File fish3.png does not exist` are received when:
* Incorrect filename provided. Make sure that the filename along with the extension are correctly sent
* File in the wrong location. Make sure that the file is in the `data/` folder of the Viper directory

---
<a name="deviceid"/>
### Device ID issues

Error messages like `[error] Device ID not provided` are received when:
* Device ID key is not included in the message. **Note** that the key is `deviceId` with a lowercase `d` at the end
* Master instructions are sent without the `master` key. Viper identifies a message as a master instruction by looking for the `master` key. If it isn't provided, it automatically assumes a channel message and looks for the deviceId

Error messages like `[error] Invalid device ID: 45` are received when:
* Incorrect deviceId is provided
* Device has not registered with Viper before. When a device registers with Viper, a message queue and channel for that deviceId is created. If this step fails, and a message with this device'd ID is received then the server cannot look up the respective queue/channel and returns this error

---
<a name="perf"/>
### Lagging / Performance Issues

If you notice lagging of gifs, images etc or general performance issues, try the following:
* Keep transparency, brightness, hue effects to a minimum and/or do not change them too fast
* Favour small gifs to videos

---
<a name="gifeffect"/>
### Effects not showing up on image

Sometimes non-animated images have a `.gif` file extension. These images will be categorized at animated gifs by Viper and will follow different code paths. If this image is **not** an animated image, the effects will not show up - for reasons unknown.

A possible solution is to convert the file into a .jpg or .png.

---
<a name="notshowing"/>
### Images / Gifs / Videos not showing up

Currently, the drawing order is Videos > Images > Gifs. That is, all videos are drawn first then images and then gifs.

Within a specific type, ordering is done by ID. That is video ID 2 will be drawn before video ID 4 - these means that ID 4 will be drawn **over** 2 (if their positioning overlaps).

---
<a name="other"/>
### Other

Your issue isn't covered here?   
Finding some part of the wiki hard to understand?    
Believe that something is incorrectly noted here?

Help us maintain the usefulness of the wiki by letting the maintainer know of the situation or contributing to the wiki yourself. Any contributions are appreciated! See [[Filing Bug Reports]] for more info.