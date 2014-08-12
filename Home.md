Welcome to the N64_Controller_Driver_FPGA wiki!


## Introduction

This project is a Quartus project file that allows an Altera DE2 board to interface with a Nintendo 64 controller.  The code is written in VHDL and it put together using a block diagram file.  

I will echo recommendations given by others who have completed similar N64 drivers.  The N64 controller communicates _very_ quickly.  A microcontroller or FPGA with a clock speed of at least 20 Mhz is recommended.  For this project, the DE2 has a clock of 80 Mhz.

This wiki is a work in progress.

## Nintendo 64 Communication Protocol

The N64 controller communicates with the N64 via 1-line serial communication.  The devices are falling-edge sensitive.  

(Will place a picture of the protocol.  until then go to [Protocol](http://www.mixdown.ca/n64dev/) )

In order for the controller to acknowledge the control device (in this case the control device is a DE2 board) an 8-bit message of 0x01 has to be sent to the controller.  The controller will _immediately_ respond with 32 bits of information.  The first 16 bits represent the status of a button.  The last 16 bits of the message contain two 8-bit signed ints giving the position of the joystick on the Cartesian Plane. 

### Issues

#### Line Echoes

There is a possibility that signal was echoing back along the line causing an extra bit to be inserted into the return message.  This insertion would cause the data to shift by one.  However, this error would arbitrarily show itself.  One possible fix, which was not tested, is to insert a dampening resistor onto the serial line.  