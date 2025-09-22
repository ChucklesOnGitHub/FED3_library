# Extinction

## Overview
The Extinction program configures FED3 to **log pokes without delivering pellets or cues**. Animals may continue to perform operant responses (left or right pokes), but these no longer result in reinforcement. This paradigm is commonly used to study how behavior changes when reinforcement is withheld, providing a direct measure of persistence, extinction curves, and residual side biases.

## Theory
In operant conditioning, extinction occurs when a previously reinforced behavior is no longer followed by reinforcement. Although the behavior may persist for some time, responding typically decreases as the animal learns that the contingency has changed. This schedule allows experimenters to quantify **how quickly responding declines**, revealing information about learning, motivation, and behavioral flexibility. FED3 ensures that **all pokes are logged with timestamps**, even though no reinforcement is delivered.

## Considerations
- **No reinforcement**: Pokes are detected and logged, but no pellets are dispensed and no cues are given.  
- **Extinction curves**: Data can be analyzed as the rate of responding over time, showing how quickly behavior declines.  
- **Persistence**: Extinction sessions reveal how long animals will continue to poke in the absence of reinforcement.  
- **Bias**: Left vs. right poke counts are logged, allowing tracking of side preferences even without reward.  
- **Baseline requirement**: Animals should first be trained on a reinforced schedule (e.g., FR1) before extinction testing.  

## Key Features
- Logs left and right pokes with timestamps.  
- No pellets are dispensed.  
- No conditioned stimulus (tone/lights) is presented.  
- Useful for studying extinction learning, persistence, and side biases.  

## Code Highlights
```cpp
if (fed3.Left) {
  fed3.logLeftPoke();    // Log left poke only
}

if (fed3.Right) {
  fed3.logRightPoke();   // Log right poke only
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
  Feeding experimentation device 3 (FED3)
  Extinction
  alexxai@wustl.edu
  December, 2020

  This project is released under the terms of the Creative Commons - Attribution - ShareAlike 3.0 license:
  human readable: https://creativecommons.org/licenses/by-sa/3.0/
  legal wording: https://creativecommons.org/licenses/by-sa/3.0/legalcode
  Copyright (c) 2020 Lex Kravitz
*/

#include <FED3.h>                                       //Include the FED3 library 
String sketch = "Ext";                                  //Unique identifier text for each sketch
FED3 fed3 (sketch);                                     //Start the FED3 object

void setup() {
  fed3.begin();                                         //Setup the FED3 hardware
}

void loop() {
  fed3.run();                                           //Call fed.run at least once per loop
  if (fed3.Left) {                                      //If left poke is triggered
    fed3.logLeftPoke();                                 //Log left poke
  }

  if (fed3.Right) {                                     //If right poke is triggered
    fed3.logRightPoke();                                //Log right poke
  }
}

```
## References
Rescorla, R. A., & Wagner, A. R. (1972). A theory of Pavlovian conditioning. In *Classical Conditioning II* (pp. 64–99). Appleton-Century-Crofts.  

Myers, K. M., & Davis, M. (2002). Behavioral and neural analysis of extinction. *Neuron*, 36(4), 567–584.  