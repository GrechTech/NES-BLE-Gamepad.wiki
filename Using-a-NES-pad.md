-----------
Parts 
-----------
1x NES controller extension cable  
1x ESP32 DevKitC  
  
Also required: 1x NES Game Pad  

------------------
Instructions 
------------------
1. Cut the NES controller extension cable in half and keep the socket end.

1. Strip 4cm of outer insulation from the NES controller extension cable.

4. Strip the wires for the required pins, use a multimeter to test which wire colour responds to which pin for your cable.

5. Crimp the wires with female dupont terminals and connect them to the IO pins shown below, or solder them directly to the pins of the ESP32 DevKit

-------------
Pin map
-------------


ESP32   | Game Pad   |  (Colour)     
--------|------------|--------------
23      |   D0       |  (-)    
22      |   Clock    |  (-)     
23      |   D1       |  (-)    
5V      |   5V       |  (Red)          
GND     |   GND      |  (White)        

```
               .--               
         GND --|O \                               (White)
Pin 22 - CL <- |O O\ -- +5V                       (Red)
Pin 23 - D0 <- |O O| <- D3 - Pin 21               (-)   
NC     - D1 -> |O O| <- D4 - Pin 19               (-)      
               '---'       
```
