## [The Teensy audio library design tool](https://www.pjrc.com/teensy/gui/)    
[<img src="https://raw.githubusercontent.com/BleepLabs/Arduino-Light-And-Sound/master/extras/audio%20tool.jpg" width="1000">](https://www.pjrc.com/teensy/gui/)   
 
This tool simplifies a lot of the work involved in setting up the framework for an audio project.  
  
On the left are a list of modules you can use. For our hardware we'll use the output ["dac"](https://www.pjrc.com/teensy/gui/?info=AudioOutputAnalog). Audio in is possible with this hardware but tricky.  
To add a module simply drag it to the middle.  
Object have inputs on the left and outputs on the right. Click and hold on one of these node and drag to another node to connect them.  
A single output can be sent to multiple inputs but an input can only have single thing routed to it.  To have multiple things coming in you'll need a [mixer](https://www.pjrc.com/teensy/gui/?info=AudioMixer4).  
   
Once you've go it all laid out, click export and the top and copy the block of code.  Put this at the top of the definition section of your code, making sure to overwrite any existing audio tool code.    
You can also import code. Either delete everything in the middle or open up an incognito window to start fresh. Then click import and paste the existing block of audio tool in there.  
  
 ![](https://raw.githubusercontent.com/BleepLabs/Arduino-Light-And-Sound/master/extras/auio-tool-code.jpg)
  

## DAC vs audio shield   
The teensy 3.2 has a built in 12 bit DAC which can output audio are a pretty decent fidelity. You can also put out audio over PWM but bit doesn't sound too great.  
The [Teensy Audio adapter](https://www.pjrc.com/store/teensy3_audio.html) can do stereo i/o at 44.1k up to 96kHzbut takes up a lot of pins.  
   
### Using the DAC on a breadboard.    
   
![](https://raw.githubusercontent.com/BleepLabs/Bleep-wiki/main/images/audio_ADC_schematic.jpg)   
![](https://raw.githubusercontent.com/BleepLabs/Bleep-wiki/main/images/audio_dac_breadboard.jpg)   
   
Any potentiometer from 1k - 10k can be used but I like [this trimmer](https://www.mouser.com/ProductDetail/Adafruit/356?qs=%2Fha2pyFaduidPXPXSuFTA1Ng%252B1sfWPNkDnD9dX48KKaHGnfisX4b0Q%3D%3D) or from [adadfruit](https://www.adafruit.com/product/356).    
[This](https://www.mouser.com/ProductDetail/CUI-Devices/SJ1-3554NG?qs=WyjlAZoYn50FPSMJgVuxug%3D%3D) 1/8" jack plugs into a breadboard nicely.    
All the Teensy 3.2s I've sent out with kits have A14, the one DAC pin, broken out to the side. If you have a regular 3.2 you'll need to solder a wire to that pin. See the [pinout diagram](https://raw.githubusercontent.com/BleepLabs/Bleep-wiki/main/images/teensy_32_pins.png).   
  
Now in the audio library just use [dac](https://www.pjrc.com/teensy/gui/?info=AudioOutputAnalog) as your output.     
Example code  
     
### Audio adapter  
The audio adapter connects to the top of any teensy to provide high quality audio.  My Bleep Base deices have it built in.   
To use it with the library you'll need to use the [i2s input](https://www.pjrc.com/teensy/gui/?info=AudioInputI2S), [i2s output](https://www.pjrc.com/teensy/gui/?info=AudioOutputI2S), and [sgtl5000 control](https://www.pjrc.com/teensy/gui/?info=AudioControlSGTL5000) objects.   
Example code   
 
