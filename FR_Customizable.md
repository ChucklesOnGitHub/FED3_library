# FR_Customizable

## Overview
While FR1 requires one response for each reward, the protocol is highly customizable, allowing experimenters to increase the number of required responses (e.g., FR2, FR5, FR10) depending on the behavioral questions being addressed. In FED-based closed economy designs, these custom schedules can be implemented continuously in the home cage, with animals earning food solely through operant performance. This flexibility enables detailed study of reinforcement processes across a wide range of effort demands.

## Theory
As the ratio requirement increases, performance shifts from simple reinforcement tracking to a more effort-dependent behavior. At low ratios (e.g., FR1–FR2), animals display steady responding and reliable food intake. At higher ratios, characteristic pause–run patterns emerge: after reinforcement, animals show longer pauses before initiating a burst of rapid responses to meet the growing requirement. Increasing ratio size taxes both motivation and motor persistence, providing a window into reinforcement efficacy and effort tolerance. Dopaminergic signaling in striatal and frontal circuits is critical for sustaining these response sequences. Stimulants that enhance dopamine release can increase run rates and reduce pause durations, whereas dopamine antagonists tend to lengthen pauses and lower response output.

## Considerations 
* **Customizable ratio size:** The FR requirement can be set to any level, making the task adaptable for probing reinforcement efficacy across effort demands.

* **Behavioral sensitivity:** Low FR schedules (FR1–FR2) ensure steady access to food and are well-suited for intake monitoring, while higher FR schedules increase effort demands and can reveal motivational differences.

* **Pause–run dynamics:** Longer pauses and slower run rates typically emerge as the FR requirement increases.

* **Welfare concerns:** When FR requirements are too high, animals may not maintain adequate intake; careful monitoring of weight and food consumption is essential.

* **Closed economy adaptation:** Continuous access requires balancing ratio size to maintain both scientific sensitivity and animal welfare.

## Key Features
* **Customizable ratio:** Any fixed number of responses can be set per pellet.
* **FR1 (baseline):** One response = one pellet; tracks total intake and meal patterns.
> Higher FRs (e.g., FR5, FR10): Require sustained bursts of responses, reveal tolerance for repetitive effort, and test motivational drive.
* **Response patterns:** Pause–run behavior becomes more pronounced as FR increases.
* **Flexible design:** Useful for studying motor output, reinforcement efficacy, and motivational shifts across effort demands.

## Code Highlights
```cpp
int FR = 6;                      // Set fixed ratio requirement
bool LeftActive = false;         // false = Right poke active, true = Left poke active

fed3.FR = FR;                    // Log/display FR value
fed3.activePoke = 0;             // Update active poke metadata if Right is active

fed3.logRightPoke();             // Log Right poke
fed3.logLeftPoke();              // Log Left poke

fed3.Feed();                     // Deliver pellet
```

## Usage
1. Upload this sketch to your FED3 using Arduino IDE.
2. Observe behavior and log file output.
3. Modify FR number as needed for your experiment.

## Logging
- Logs pellet events, poke activity, timeouts, and more depending on sketch.

## Full Code
```cpp
/*
  Feeding experimentation device 3 (FED3)
  Customizable Fixed Ratio Example

  Lex Kravitz
  alexxai@wustl.edu
  December, 2020

  This project is released under the terms of the Creative Commons - Attribution - ShareAlike 3.0 license:
  human readable: https://creativecommons.org/licenses/by-sa/3.0/
  legal wording: https://creativecommons.org/licenses/by-sa/3.0/legalcode
  Copyright (c) 2020 Lex Kravitz
*/

////////////////////////////////////////////////////
// Customize the FR number and which poke is active
////////////////////////////////////////////////////
int FR = 6;
bool LeftActive = false;                               //Set to false to make right poke active

////////////////////////////////////////////////////
// Start FED3 library and make the fed3 object
////////////////////////////////////////////////////
#include <FED3.h>                                     //Include the FED3 library 
String sketch = "FRCustom";                           //Unique identifier text for each sketch
FED3 fed3 (sketch);                                   //Start the FED3 object

void setup() {
  fed3.begin();                                       //Setup the FED3 hardware
  fed3.FR = FR;                                       //Share the FR ratio with the fed3 library so it is logged on the SD card and displayed on the screen
  if (LeftActive == false) {
    fed3.activePoke = 0;                              //update the activepoke variable in the FED3 library for logging and display. This defaults to 1, so only set to 0 if LeftActive == false
  }
}
void loop() {
  fed3.run();                                         //Call fed.run at least once per loop

  // If Left poke is triggered
  if (fed3.Left) {
    fed3.Click();                                 //click stimulus
    fed3.logLeftPoke();                               //Log left poke
    if (LeftActive == true) {
      if (fed3.LeftCount % FR == 0) {                 //if fixed ratio is  met
        fed3.ConditionedStimulus();                   //deliver conditioned stimulus (tone and lights)
        fed3.Feed();                                  //deliver pellet
      }
    }
  }

  // If Right poke is triggered
  if (fed3.Right) {
    fed3.logRightPoke();                              //Log Right poke
    fed3.Click();                                 //click stimulus
    if (LeftActive == false) {
      if (fed3.RightCount % FR == 0) {                 //if fixed ratio is  met
        fed3.ConditionedStimulus();                   //deliver conditioned stimulus (tone and lights)
        fed3.Feed();                                  //deliver pellet
      }
    }
  }
}

```
