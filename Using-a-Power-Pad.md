-----------
Parts 
-----------
1x NES controller extension cable  
1x ESP32 DevKitC  
  
Also required: 1x NES Power Pad  

------------------
Instructions 
------------------
1. Cut the NES controller extension cable in half and keep the socket end.

1. Strip 4cm of outer insulation from the NES controller extension cable.

1. Wiring
     - If using the device for just PowerPads and/or Zappers, then wiring Clock, LATCH (D0), D3 and D4 is required. This may require a different cable to wire to the socket, if the original one does not have enough wires for all connections. 

     - If using the device for Zappers, PowerPads and normal controllers, then wiring D1 is required as well as Clock, LATCH (D0), D3 and D4. This may require a different cable to wire to the socket, if the original one does not have enough wires for all connections.  

4. Strip the wires for the required pins, use a multimeter to test which wire colour responds to which pin for your cable.

5. Crimp the wires with female dupont terminals and connect them to the IO pins shown below, or solder them directly to the pins of the ESP32 DevKit

-------------
Pin map
-------------


ESP32   | Power Pad  |  (Colour)     
--------|------------|--------------
23      |   D0       |  (-)    
22      |   Clock    |  (-)     
21      |   D3       |  (Yellow)    
19      |   D4       |  (Black)     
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
