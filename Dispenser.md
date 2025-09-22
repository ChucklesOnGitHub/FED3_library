# Dispenser

## Overview
The Basic Pellet Dispenser program configures FED3 to act as a simple feeder that delivers a pellet whenever a **HIGH pulse is detected on the BNC input port.** Unlike fixed ratio or progressive ratio tasks, there is no requirement for operant responding; instead, reinforcement is triggered externally by another device or signal. This makes FED3 usable as a standalone pellet dispenser or as part of integrated experimental setups, where pellet delivery is synchronized with external events such as neural recordings, stimulus presentations, or other behavioral hardware. FED3 logs the **timestamp of pellet removal**, ensuring accurate intake records even in externally controlled contexts.

## Theory
This mode is not an operant conditioning schedule but rather a **triggered delivery system.** By accepting external TTL signals, FED3 can be incorporated into larger experimental frameworks in which reinforcement is tied to events outside of the animal’s direct responses. Because FED3 enforces that no new pellet is dispensed until the previous pellet is removed, it prevents clogging and ensures accurate food delivery logging. Researchers can therefore use FED3 both as a reliable feeder and as a synchronized reinforcement module within multi-device experiments.

## Considerations
- **External control**: Pellet delivery depends entirely on pulses sent to the BNC input from another device.  
 
- **Single-pellet enforcement**: FED3 will not dispense another pellet until the prior one has been removed. 
 
- **Sleep mode disabled**: To ensure continuous readiness, the device does not enter low-power sleep.  

- **Display**: Poke indicators are disabled on the OLED screen, since pokes are not used in this program.  

- **Logging**: Only pellet removals are timestamped and recorded; no operant data are collected.  

## Key Features
- External TTL pulse to BNC port → pellet delivery.  
- Paired with **conditioned stimulus** (light + tone) before each pellet.  
- Logs pellet removal times to SD card.  
- No operant responses required.  
- Integrates FED3 into larger behavioral or electrophysiology setups as a synchronized feeder.  

## Core Highlights
```cpp
fed3.ReadBNC(true);            // Read BNC input
if (fed3.BNCinput) {           
  fed3.ConditionedStimulus();  // Tone + lights
  fed3.Feed();                 // Dispense pellet
}
```
## Usage
1. Upload this sketch to your FED3 using Arduino IDE.
2. Observe behavior and log file output.
3. Modify variables as needed for your experiment.

## Logging
- Logs pellet events, poke activity, timeouts, and more depending on sketch.

## Full Code
```cpp
/*
  Basic Pellet Dispenser
  FED3 will dispense a pellet when it detects a HIGH pulse on the BNC port.  It will not dispense another until that pellet is removed.  Timestamps of pellet removal are logged.
  alexxai@wustl.edu
  January, 2021

  This project is released under the terms of the Creative Commons - Attribution - ShareAlike 3.0 license:
  human readable: https://creativecommons.org/licenses/by-sa/3.0/
  legal wording: https://creativecommons.org/licenses/by-sa/3.0/legalcode
  Copyright (c) 2020, 2021 Lex Kravitz
*/

#include <FED3.h>                                       //Include the FED3 library 
String sketch = "Dispenser";                            //Unique identifier text for each sketch
FED3 fed3 (sketch);                                     //Start the FED3 object

void setup() {
  fed3.DisplayPokes = false;                            //turn off poke indicators on screen
  fed3.disableSleep();                                  //disable sleep for this program as the BNC port is not currently set up as an interrupt
  fed3.begin();                                         //Setup the FED3 hardware
}

void loop() {
  fed3.run();                                           //Call fed.run at the top of the void loop
  fed3.ReadBNC(true);                                   //This sets the BNC to be input and reads it.  The boolean argument refers to whether you want the green LED on the Adalogger board insied of FED3 to blink when it detects an input (true) or not (false)
  if (fed3.BNCinput) {                                  //If HIGH is detected on BNC input
    fed3.ConditionedStimulus();                         //Deliver conditioned stimulus (tone and lights)
    fed3.Feed();                                        //Deliver pellet
  }
}

```
