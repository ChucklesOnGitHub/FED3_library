## Overview

## Task overview
- [ ] FED3 automatically dispenses a pellet
- [ ] Whenever the pellet is removed by the mouse FED3 will dispense another one
- [ ] An optional timeout period can be included after each pellet is taken

## Logging
- Logs pellet events and pokes (even though pokes don't do anything)

## Example data
- add link to example data

## Analysis notebook
- add notebook link

## Full Code
```cpp
/*
  Feeding experimentation device 3 (FED3)
  Free Feeding mode

  alexxai@wustl.edu
  December, 2020

  This project is released under the terms of the Creative Commons - Attribution - ShareAlike 3.0 license:
  human readable: https://creativecommons.org/licenses/by-sa/3.0/
  legal wording: https://creativecommons.org/licenses/by-sa/3.0/legalcode
  Copyright (c) 2020 Lex Kravitz
*/

#include <FED3.h>                                       //Include the FED3 library 
String sketch = "FreeFeed";                             //Unique identifier text for each sketch (this will show up on the screen and in log file)
FED3 fed3 (sketch);                                     //Start the FED3 object

void setup() {
  fed3.begin();                                         //Setup the FED3 hardware
  fed3.DisplayPokes = false;                            //Customize the DisplayPokes option to 'false' to not display the poke indicators
}

void loop() {
  fed3.run();                                           //Call fed.run at least once per loop
  fed3.Feed();                                          //Drop pellet
  fed3.Timeout(5);                                      //5s timeout
}

```
