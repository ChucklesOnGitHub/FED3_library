# Fixed Ratio 1 (FR1)

## Overview
The Fixed Ratio (FR) schedule was first described in _Schedules of Reinforcement_ by Ferster and Skinner (1957) as one of the earliest and most reliable methods for studying the relationship between response output and reinforcement. In an FR task, an animal must complete a fixed number of operant responses (e.g., a nosepoke) to obtain each reward, with the ratio remaining constant across opportunities. In a FED-based closed economy design, the device is continuously available in the home cage, and animals earn food exclusively through task performance rather than through discrete daily sessions. This arrangement eliminates the need for food restriction and allows long-timescale measurement of operant behavior in a naturalistic environment.

## Theory
Performance under FR schedules reflects both response vigor and the animal’s tolerance for repetitive effort. A hallmark behavioral feature is the pause–run pattern: animals pause after reinforcement before initiating a rapid run of responses until the next reinforcer is earned. Dopaminergic transmission in neural circuits is central for sustaining these response sequences (Aberman et al., 1998). Stimulants that enhance dopamine release increase response rates, whereas dopamine antagonists or lesions reduce responding, typically by extending pause durations or slowing run rates. Thus, FR performance provides a stable measure of reinforcement efficacy and motor output, though it is less sensitive to subtle motivational shifts.

## Considerations
- **Continuous availability:** Because the FED is present in the cage, there are no discrete session boundaries; instead, responding is distributed across the day–night cycle.
- **Reinforcement cues:** Clear signals (light, tone, or vibration) should differentiate between active responses, inactive responses, and pellet delivery to maintain operant contingencies.
- **Ratio size selection:** Low FR requirements (e.g., FR1-FR5) support steady pellet access and are useful for maintaining body weight, whereas higher FRs increase effort demands and can reduce intake if requirements exceed the animal’s capacity.
- **Sustained access and welfare:** Because all food is earned through the task, ratio sizes must be calibrated so that animals can reliably maintain body weight without excessive effort. Monitoring intake and weight over days is essential.

## Key FR1 Features
- **One left poke = one pellet dispensed.**
- Tracks total food intake.
- Allows analysis of meal schedules, bout structure, and intake patterns.
- Flexible poke-to-pellet ratio (modifiable in the sketch).
- Response rate (responses per unit time, often analyzed across circadian phases).
- Temporal patterns of responding, which can reveal adaptation to the fixed ratio requirement across days.
- For customizing the FR pellet to task ratio go to [FR Customizable](https://github.com/KravitzLabDevices/FED3_library/wiki/FR_Customizable)

## Usage
1. Upload this sketch to your FED3 using Arduino IDE.
2. Observe behavior and review the log file output.
3. Modify the poke-to-pellet ratio if different reinforcement contingencies are required.

## Logging
Header Example for what is being logged by device.

<img width="650" height="22" alt="FR1 Header 1" src="https://github.com/user-attachments/assets/89cecb2e-3e12-4bb5-83a7-e80ead960d0a" />
<img width="801" height="22" alt="FR1 Header 2" src="https://github.com/user-attachments/assets/4f397173-bce3-443b-8d24-baf4f732f216" />

Data Logged:                          
* MM:DD:YYYY hh:mm:ss: Datetime, and time of day
* Library_Version: Version of the Fed3 Arduino Library
* Session_type: Type of task
* Device_Number: Device number set in the `DeviceNumber` Excel file
* Battery_Voltage: Battery charge
* Motor_Turns: Turns of the motor per pellet dispense 
* FR: Type of FR"X"
* Event: Left or Right poke, with or without pellet
* Active_Poke: Which side is the "Active" reward poke
* Left_Poke_Count: Number of Left pokes 
* Right_Poke_Count: Number of Right pokes
* Pellet_Count: Number of pellets dispensed 
* Block_Pellet_Count, 
* Retrieval_Time, 
* InterPelletInterval, 
* Poke_Time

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
> 
## References

Ferster, C. B., & Skinner, B. F. (1957). _Schedules of Reinforcement_. Appleton-Century-Crofts.

Aberman, J. E., Ward, S. J., & Salamone, J. D. (1998). Effects of dopamine antagonists on feeding and operant behavior: Behavioral specificity, arousal, and anhedonia. _Psychopharmacology_, 138(1), 51–60.