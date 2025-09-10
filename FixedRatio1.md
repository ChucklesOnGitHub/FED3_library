# FixedRatio1

## Overview
One left poke on either side causes one pellet to be dispensed. 
This poke to pellet ratio can be changed depending on experimental needs.

## Key Features
- Tracking food intake
- Patterning Meal schedules and length


## Usage
1. Upload this sketch to your FED3 using Arduino IDE.
2. Observe behavior and log file output.
3. Modify poke to pellet ratio as needed for your experiment.

## Logging
Header Example for what is being logged by device.
<img width="1443" height="23" alt="FR1 Headers" src="https://github.com/user-attachments/assets/bd1cd351-1498-4f78-9491-4a7ce0e2bf26" />
Data Logged
MM:DD:YYYY hh:mm:ss (Datetime), Library_Version, Session_type, Device_Number, Battery_Voltage, Motor_Turns, FR, Event, Active_Poke, Left_Poke_Count, Right_Poke_Count, Pellet_Count, Block_Pellet_Count, Retrieval_Time, InterPelletInterval, Poke_Time

## Sample data
- [Sample FR1 Data](https://github.com/KravitzLabDevices/FED3_library/tree/main/extras/sampleData/FR1)

## Analysis
- [Link to analysis notebook](https://colab.research.google.com/drive/1FhZwI1UzSeIcYaiYvEI7VmstcwStGBC5)


## Full Code
```cpp
/*
  Feeding experimentation device 3 (FED3)
  Fixed Ratio 1
  alexxai@wustl.edu
  December, 2020

  This project is released under the terms of the Creative Commons - Attribution - ShareAlike 3.0 license:
  human readable: https://creativecommons.org/licenses/by-sa/3.0/
  legal wording: https://creativecommons.org/licenses/by-sa/3.0/legalcode
  Copyright (c) 2020 Lex Kravitz
*/

#include <FED3.h>                                       //Include the FED3 library 
String sketch = "FR1";                                  //Unique identifier text for each sketch
FED3 fed3 (sketch);                                     //Start the FED3 object

void setup() {
  fed3.begin();                                         //Setup the FED3 hardware
}

void loop() {
  fed3.run();                                           //Call fed.run at least once per loop
  if (fed3.Left) {                                      //If left poke is triggered
    fed3.logLeftPoke();                                 //Log left poke
    fed3.ConditionedStimulus();                         //Deliver conditioned stimulus (tone and lights for 200ms)
    fed3.Feed();                                        //Deliver pellet
  }

  if (fed3.Right) {                                     //If right poke is triggered
    fed3.logRightPoke();                                //Log right poke
  }
}

```
