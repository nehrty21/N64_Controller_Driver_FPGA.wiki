Welcome to the N64_Controller_Driver_FPGA wiki!

![N64 Controller](http://i.imgur.com/aSAyF0j.jpg)

## Introduction

This project is a Quartus project file that allows an Altera DE2 board to interface with a Nintendo 64 controller.  The code is written in VHDL and is put together using a block diagram file.  

I will echo a recommendation given by others who have completed similar N64 drivers.  The N64 controller communicates _very_ quickly.  A microcontroller or FPGA with a clock speed of at least 20 Mhz is recommended.  For this project, the DE2 has a clock of 80 Mhz.

This wiki is a work in progress.

## Nintendo 64 Communication Protocol

The N64 controller communicates with the N64 via 1-line serial communication.  The devices are falling-edge sensitive.  

 **Waveform for a '1' bit**

![Waveform for a '1' bit](http://i.imgur.com/3Idw8qt.png)

**Waveform for a '0' bit**

![Waveform for a '0' bit](http://i.imgur.com/V65Kmbv.png)
 




(Will place a picture of the protocol.  until then go to [Protocol](http://www.mixdown.ca/n64dev/) )

In order for the controller to acknowledge the control device (in this case the control device is a DE2 board) a 9-bit 'poll' message of 0b000000011 has to be sent to the controller.  The controller will _immediately_ respond with 32 bits of information.  

**Poll and Reply**

![](http://i.imgur.com/Wlgl6pV.png)


**Button-Bit Assignments**

![](http://i.imgur.com/PzrkhcB.png)

The first 16 bits represent the status of a button.  The last 16 bits of the message contain two 8-bit signed ints giving the position of the joystick on the Cartesian Plane. 

**Poll and Response As Seen from an O-scope**

![](http://i.imgur.com/zWU56by.jpg)

### Issues

#### Line Echoes

There is a possibility that signal was echoing back along the line causing an extra bit to be inserted into the return message.  This insertion would cause the data to shift by one.  However, this error would arbitrarily show itself.  One possible fix, which was not tested, is to insert a dampening resistor onto the serial line.  

#### 