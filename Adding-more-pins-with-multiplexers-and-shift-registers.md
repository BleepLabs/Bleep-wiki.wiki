A **multiplexer** or "mux" is a switch that is digitally controlled.  
We can use it to expand the Teensy’s inputs or outputs. 
  
The [4051](https://www.mouser.com/ProductDetail/Texas-Instruments/CD4051BEE4?qs=sGAEpiMZZMtxrAS98ir%252Bsxft%252BX%2FXFJFUJC53RfxALSI%3D) is cheap and easy to use and doesn't require any other components. They work even better when they share the same digital control pins as seen here.  You can also use the mux in the other direction if you'd like to have a single analogWrite pin control 8 or more LEDs.   

See [this code](https://github.com/BleepLabs/Dadageek-August20/blob/master/Class_5/mux_example/mux_example.ino) for more info. It uses the same pins as this diagram.  
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/mux-wiring.png)
  
  
A **shift register** also you to add many more digital inputs or outputs with only 3 digital pins, no matter how many chips you use.  
[Adding inputs](https://www.arduino.cc/en/tutorial/ShiftIn) with a CD4021 or 74HC165  
[Adding outputs](https://www.arduino.cc/en/tutorial/ShiftOut) with a 74HC595  