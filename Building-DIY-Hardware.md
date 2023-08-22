-----------
Software
-----------
[Setting up the build environment](https://github.com/GrechTech/NES-BLE-Gamepad/wiki/Setting-up-the-build-environment  )

-----------
Parts 
-----------
1x NES controller extension cable  
1x ESP32 DevKitC  

NOTE: Some NES controller extension cables lack the pins for D3 and D4, these are required for PowerPad and Zapper modes.   
If your cable lacks these pins and you require these modes, you can open the female socket to re-organise the pins or use a cable with more internal wires as necessary.  

------------------
Instructions 
------------------
1. Cut the NES controller extension cable in half and keep the socket end.

1. Strip 4cm of outer insulation from the NES controller extension cable.

4. Strip the wires shown on the diagram below, use a multimeter to test which wire colour responds to which pin for your cable.

5. Crimp the wires with female Dupont terminals and connect them to the IO pins shown below, or solder them directly to the pins of the ESP32 DevKit

-------------
Pin map
-------------
NOTE: Colour is a guideline only, and some NES extension cables may use different colours for each wire.  
NOTE: Use the 3.3V output of the ESP32 to input to the 5V pin of the NES port, Zappers & pads will operate fine at 3.3V with no risk of damage. Using 5V would introduce risk of damaging the ESP32's IO ports, which while technically 5V tolerant, should not be used with 5V outputs for extended periods of time.  

ESP32   |  NES port  |  (Colour)     
--------|------------|--------------
3.3V    |   5V       |  (Blue)          
GND     |   GND      |  (Green)        
23      |   D0       |  (Yellow)    
22      |   Clock    |  (Orange)     
21      |   D3       |  (Brown)    
19      |   D4       |  (Black)     
18      |   D1       |  (Red)    


```
      .--               
GND --|O \     
CL <- |O O\ -- +5V    
D0 <- |O O| <- D3     
D1 -> |O O| <- D4          
      '---'       
```

