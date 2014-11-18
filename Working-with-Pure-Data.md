Pure Data is a useful software application which can allow you to send OSC messages back and forth with the Processing software. Similar to the Max MSP application, it works by creating different objects and connecting them from input to output. 

In our project, Pure Data was used as a replacement "RIME" to test whether the Processing code was compiling successfully. The only information required would be the IP Address and the Port you wish to send the information to. 

Initially we used an iPhone application called "TouchOSC" which allows us to send and receive OSC messages to different devices. Once the connection was made successfully, we began creating Pure Data functions to send OSC messages directly to the Processing application containing the main Viper code. Since RIME will be sending the messages to a different port, we can create a test station where we send each message to all ports between 12000 and 12015. 

The test station is included in the image attached to this post. 

The messages should be sent in a JSON format as shown in the image included. Additionally, the channel in which the messages will be sent is determined by the Device Identification number. By keeping the Device ID the same for all the messages we can send all of them through one single channel. 

[PD Test Station ](http://tinypic.com/r/2d27j3q/8)

The sending of the messages must be done manually through Pure Data by pressing the "Send" button. In RIME we expect this to occur through a series of gestures. 

To fully test the system, we need to send every type of command such as "Grey" or "Blur" to Processing and observe the result. Additionally, we need to test for commands which are not in the system to show that it will only work for predefined image manipulations. 

When this application is used as a replacement for RIME, we find that the image manipulations occur as expected.