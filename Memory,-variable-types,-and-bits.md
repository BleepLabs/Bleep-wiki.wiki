### Memory types  
The Teensies two main types of memory, flash and RAM.  
The Teensy 3.2 has 256k bytes of flash memory aka program space and 64k bytes of RAM.    
On the 4.1 there is about 8MB of flash and 524 kB of RAM.  
  
**Program space** cannot be changed by the code, it is written once when uploading then stays. It is non-volatile meaning that it stays there when the Teensy is unpowered.    
**RAM** is where all the variables are held. It is volatile.    
There's also **[EEPROM](https://www.pjrc.com/teensy/td_libs_EEPROM.html)**, a special type of memory in the Teensy that persists after the power is turned off. You can only write to it 100k times or so. This seems like a lot but it's easy to do things very quickly and will burn out when used [incorrectly](https://hackaday.com/2021/02/11/tesla-recalls-cars-with-emmc-failures-calls-part-a-wear-item/). There is 2048 bytes 3.2 and 4284 bytes on the 4.1 so it's just for storing a few setting usually. 
     
### Variable Types  
In Arduino an integer, `int`, is usually a 16 bit number that can hold values from -32,768 to 32,767.  
On the Teensy, though it's 32 bits. -2,147,483,648 to 2,147,483,647.  
A `long` is also 32 bits.   
So why have I been telling you to use them both?! Well if you look at other Arduino examples the usually assume an `int` is 16 and `long` is 32.  
Bytes are 1 byte, 0-255.
`Float` is 32 bits but they hold values in a type of equation so act a little different and take more time to work with.   
`unsigned int` or `unsigned long` can't hold negative values so then can hold a value up to 4,294,967,295.  
If you go over the maximum value a variable can hold it will wrap around to 0. For example if you try to put 256 into a byte, the byte will hold the value 0.  
  
On the teensy you can also use `int16_t` `int32_t` `int64_t` for signed integers form 16-64  bits as well as `uint16_t` `uint32_t` `uint64_t` for unsigned versions. I use these a lot as the are more explicit.  
   
### Bits and Bytes  
By default analogWrite can output a value from 0-255, corresponding to 8 bits.     
The default analogRead is 0-1023, 10bits.  
Both of these can be have their resolution increased to 12 bits, 0-4095. using these lines in setup:  
`analogWriteResolution(12);  `  
`analogReadResolution(12);`    
PWM rate can be controlled on the Teensy as well. [See this page](https://www.pjrc.com/teensy/td_pulse.html).  
   
### Bit counting    
Every time you go up a bit you double the value you can hold.   
1 bit, 2 values, 0-1  
2 bits, 4 values, 0-3  
3 bits, 8 values, 0-7  
8 bits, 256 values, 0-255  
10 bits, 1024 values, 0-1023  
12 bits, 4096 values, 0-4095  
16 bits, 65536 values, 0-65535  
32 bits, 4294967296 values (~4 billion)  
64 bits, 18446744073709551616 values (~18 quintillion, or about how many millimeters there are in 2 light years)  




