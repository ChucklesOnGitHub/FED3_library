# Fixed Ratio 1 (FR1)

## Overview
The `FR1` program implements a fixed ratio schedule where a single left poke results in the delivery of one pellet. This simple schedule is often used for training or baseline food intake measurement. The ratio can be modified as needed for experimental purposes.

## Key Features
- **One left poke = one pellet dispensed.**
- Tracks total food intake.
- Allows analysis of meal schedules, bout structure, and intake patterns.
- Flexible poke-to-pellet ratio (modifiable in the sketch).

## Usage
1. Upload this sketch to your FED3 using Arduino IDE.
2. Observe behavior and review the log file output.
3. Modify the poke-to-pellet ratio if different reinforcement contingencies are required.

## Logging
Header Example for what is being logged by device.

<img width="650" height="22" alt="FR1 Header 1" src="https://github.com/user-attachments/assets/89cecb2e-3e12-4bb5-83a7-e80ead960d0a" />
<img width="801" height="22" alt="FR1 Header 2" src="https://github.com/user-attachments/assets/4f397173-bce3-443b-8d24-baf4f732f216" />

Data Logged:                          
MM:DD:YYYY hh:mm:ss (**Datetime**), Library_Version, Session_type, Device_Number, Battery_Voltage, Motor_Turns, FR, Event, Active_Poke, Left_Poke_Count, Right_Poke_Count, Pellet_Count, Block_Pellet_Count, Retrieval_Time, InterPelletInterval, Poke_Time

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
