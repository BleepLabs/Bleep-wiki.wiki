# Photocells   
Changes resistance based on how much light is hitting it. More light, lower resistance.   
To use it with the Teensy, hook one side of the photocell to the positive power row and the other to the analogRead pin. Also attached to the analog read  pin is one side of a 10k - 100k resistor. The other side of the resistor goes to ground.  The analogRead will return a smaller number when it's darker.  
     
![](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/photocell.jpg?raw=true)    
  
Just a photocell attached to the analogRead pin and 3.3V wouldn't work. Voltage is pretty unaffected by simple resistance. You need a second resistor to create a voltage divider, just like a potentiometer.   
   
Different photocells have different resistances when bright and dark as well as reaction times. The [ones](https://www.aliexpress.com/item/4001217401336.html) I've sent out with all my kits are about 1M ohm in the dark and 15k in bright light and are about are about as quick to respond as photocells can be.       
    