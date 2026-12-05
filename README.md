you can run pong on arduino using custom code and minimal libraries!

to get started:

1. gather materials:

  a. arduino nano(same connections will work, just different power cables)

  b. jumper wires

  c. joystick module(with button)
  
  d. 4 pin oled display

  e. 9v connector

2. make custom wires

  a. power wires:
  
    I. cut in half four female-female wires. two black, two red.
    
    II. strip each wire at the cut about 1/2 cm.

    III. twist the inner copper together using one color, do the same with the other color

    IV. solder the copper. 

    V. put a tube of heat shrink on the wires with one wire on one side and three on the other. the wires can be quite delicate, so be careful. heat the shrink.

  b. main power cable

    I.  cut in half one male-female a white wire
    
    II. strip the 9v connector and the white wires at the end you cut.
    
    III. solder the male half to the cathode(black wire), and the other half to the anode(red wire)
    
3. connections:

  a. screen:
  
    I. scl-a5
    
    II. sda-a4
    
    III. vcc-custom anode cable(red)

    IV. gnd-custom cathode cable(black)

  b. joystick
    
    I. +5v-custom anode cable(red)
    
    II. gnd-custom cathode cable(black)
    
    III. vrx-a1

    IV. vry-a0

    V. sw-d2
  
  c.power
    
    I. 5v-custom anode cable(red)
    
    II. gnd-custom cathode cable(black)
    
    III. vin-battery anode(red on 9v)

    IV. gnd-battery cathode(black on 9v)

4. code:

  a. open arduino ide and plug in your nano with the correct cable that supports data through the built in port.

  b. in the top square, select the arduino nano board

  c. upload the code

  d. press the upload arrow.
  
5. enjoy! feel free to modify the code to learn, but please don't sell my creation.

Thanks! <3
    
