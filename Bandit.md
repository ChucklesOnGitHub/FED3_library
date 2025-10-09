# Two-Armed Bandit

## Overview
The two-armed bandit paradigm was first formalized by Robbins (1952) as a mathematical framework for sequential decision-making under uncertainty. The problem was framed through the metaphor of a gambler faced with multiple slot machines (“one-armed bandits”), each with an unknown probability of payout, who must balance exploration of lesser-known options against exploitation of the most rewarding one. This framework was soon adapted into psychology experiments to study reinforcement-driven choice, and later into animal operant tasks where subjects select between two responses, each associated with probabilistic reward delivery. In neuroscience, the task has become a central tool for studying reinforcement learning (Sutton & Barto, 1998) and the neural computations supporting flexible decision-making (Daw et al., 2006). In a FED-based closed economy design, the two-armed bandit can be continuously available in the home cage, allowing animals to earn all food through probabilistic choices and enabling long-timescale, naturalistic measurement of reinforcement learning. with fixed reward probabilities. It is designed to assess decision-making under probabilistic reinforcement and measure learning.

## Theory
Performance on the two-armed bandit reflects integration of reinforcement history, probabilistic outcome tracking, and the ability to flexibly adapt when contingencies shift. Central to this process is dopaminergic prediction error signaling: unexpected rewards generate positive errors that reinforce chosen actions, while unexpected omissions generate negative errors that weaken choice tendencies. Striatal circuits encode value estimates of each option, while prefrontal regions support exploration–exploitation balance and adaptive switching. Pharmacological manipulations of dopamine transmission bias these dynamics dopamine-enhancing drugs favor exploitation of high-value options, while antagonists or lesions increase perseveration or random choice. Thus, the bandit task provides a sensitive assay of reinforcement learning and cognitive flexibility.

## Considerations
- **Reward probability structure:** Can be stationary (fixed reward probabilities) or dynamic (probabilities change across blocks) depending on the learning process under study.

- **Feedback cues:** Clear sensory cues (e.g., lights or tones) should signal both the chosen port and reward outcome to maintain contingency learning.

- **Exploration–exploitation balance:** Reward schedules must be tuned to prevent trivial biases while still encouraging meaningful exploration.

- **Closed economy context**: Continuous access requires probability calibration so that animals reliably maintain body weight while engaging in choice behavior.

- **Analysis opportunities:** Beyond raw choice rates, analyses include win-stay/lose-shift patterns, learning curves, and reinforcement learning model fits (e.g., learning rate, exploration parameters).


## Key Features
- Two operant options, each linked to independent probabilistic reward schedules.
Example: one port delivers a pellet with 80% probability, the other with 20%.
- Includes the ability to swap port probabilities after a certain number of rewards are earned, probing flexibility and adaptation.
- Captures choice preference and reinforcement learning strategies.
- Sensitive to dopaminergic and prefrontal manipulations of decision-making.
- Enables long-term, naturalistic measurement when implemented in a closed economy.
- Supports computational modeling of learning dynamics, including value updating and pre-reversal accuracy.

## [Bandit Analysis Notebook](https://colab.research.google.com/drive/1JKCoL8NKUp12XPLu2W7i11O0WLxl71fN?usp=sharing)

## Code Highlights
```cpp
String sketch = "Bandit";                 // Task identifier in log files
FED3 fed3(sketch);                        // Initialize FED3 object
int pellet_counter = 0;                   // Counts rewarded pellets in current block
int probs[2] = {80, 20};                  // Reward probability options (complementary)

void setup() {
  fed3.begin();                           // Initialize FED3 hardware & SD card
  fed3.pelletsToSwitch = 30;              // Switch block after 30 rewarded pellets
  fed3.prob_left = 80;                    // Start: left = 80%, right = 20%
  fed3.prob_right = 20;
  fed3.allowBlockRepeat = false;          // Prevent repeating same block twice
}

void loop() {
  fed3.run();                             // Keep FED3 running & logging

  // --- Switch probabilities after block completes ---
  if (pellet_counter == fed3.pelletsToSwitch) {
    pellet_counter = 0;                   // Reset counter
    int new_prob = probs[random(0,2)];    // Pick 80 or 20 at random
    while (!fed3.allowBlockRepeat && new_prob == fed3.prob_left)
      new_prob = probs[random(0,2)];      // Avoid repeating last block
    fed3.prob_left = new_prob;            // Update left probability
    fed3.prob_right = 100 - new_prob;     // Right side complements left
  }

  // --- Left poke behavior ---
  if (fed3.Left) {
    fed3.logLeftPoke();                   // Log the left poke
    if (random(100) < fed3.prob_left) {   // Rewarded with prob_left chance
      fed3.ConditionedStimulus();         // Play lights/tone
      fed3.Feed();                        // Deliver pellet
      pellet_counter++;                   // Increment reward count
    } else {
      fed3.Timeout(10, true, true);       // 10s timeout + white noise
    }
  }

  // --- Right poke behavior (same as left) ---
  if (fed3.Right) {
    fed3.logRightPoke();                  // Log the right poke
    if (random(100) < fed3.prob_right) {  // Rewarded with prob_right chance
      fed3.ConditionedStimulus();         // Lights/tone cue
      fed3.Feed();                        // Deliver pellet
      pellet_counter++;                   // Add to block count
    } else {
      fed3.Timeout(10, true, true);       // Timeout if not rewarded
    }
  }
}

```

## Usage
1. Upload this sketch to your FED3 using Arduino IDE.
2. Observe behavior and log file output.
3. Modify high and low probability variables as needed for your experiment.
- Examples of probabilities which are used, 100-0 and 80-20
4. Modify how many pellets to switch probability ports as needed
- Typical usage is 20 pellets then switch

## Sample data
- [Sample Bandit Data](https://github.com/KravitzLabDevices/FED3_library/tree/main/extras/sampleData/Bandit)

## Logging
Header Example for what is being logged by device.

<img width="838" height="22" alt="Bandit header 1" src="https://github.com/user-attachments/assets/94f0286d-380a-4fc2-8755-3771521cfc84" />
<img width="825" height="23" alt="Bandit header 2" src="https://github.com/user-attachments/assets/1e5ff342-fbfe-4fb9-809a-fa488cfad2de" />

Data Logged:                          
* MM:DD:YYYY hh:mm:ss: Datetime, and time of day
* Library_Version: Version of the Fed3 Arduino Library
* Session_type: Type of task
* Device_Number: Device number set in the `DeviceNumber` Excel file
* Battery_Voltage: Battery charge
* Motor_Turns: Turns of the motor per pellet dispense 
* Pelletstoswitch: How many pellets left before a probability switch
* Event: Left or Right poke, with or without pellet
* High_prob_poke: Which side is the "High Probability" reward poke
* Left_Poke_Count: Number of Left pokes 
* Right_Poke_Count: Number of Right pokes
* Pellet_Count: Number of pellets dispensed 
* Block_Pellet_Count: Number of pellets in a "block", in this case the number of pellets before a switch happens 
* Retrieval_Time: Time it takes the animal to retrieve pellet after dispensation (ms)
* InterPelletInterval: Time between pellets (s)
* Poke_Time: Time the animal is touching the sensor (ms)
## Full Code
```cpp

/*
  Feeding experimentation device 3 (FED3)
  Bandit task

  This example shows a simple 2-armed bandit task. Here, the reward probabilities of left and right 
  always add 100, and change simultaneously. Thus, this is a special case of the 2-armed bandit task 
  that is equivalent to a probabilistic reversal task. 

  Code written by alexxai@wustl.edu and meaghan.creed@wustl.edu and alegariamacal@wustl.edu
  June, 2023

  This project is released under the terms of the Creative Commons - Attribution - ShareAlike 3.0 license:
  human readable: https://creativecommons.org/licenses/by-sa/3.0/
  legal wording: https://creativecommons.org/licenses/by-sa/3.0/legalcode
  Copyright (c) 2020 Lex Kravitz
*/

#include <FED3.h>                                      //Include the FED3 library 
String sketch = "Bandit";                             //Unique identifier text for each sketch, change string only. 
FED3 fed3 (sketch);                                   //Start the FED3 object - don't change

int pellet_counter = 0;                               //pellet counter variable
int timeoutIncorrect = 10;                            //timeout duration in seconds, set to 0 to remove the timeout
int probs[2] = {80,20};                               //Reward probability options
int new_prob = 0;                
String last_poke = "";


void setup() {
  fed3.countAllPokes = false;
  fed3.pelletsToSwitch = 30;                          // Number of pellets required to finish the block and change reward probabilities
  fed3.prob_left = 80;                                // Initial reward probability of left poke
  fed3.prob_right = 20;                               // Initial reward probability of right poke
  fed3.allowBlockRepeat = false;                      // Whether the same probabilities can be used for two blocks in a row
  fed3.begin();                                       // Setup the FED3 hardware, all pinmode screen etc, initialize SD card
}

void loop() {
  //////////////////////////////////////////////////////////////////////////////////
  //  This is the main bandit task. In general it will be composed of three parts:
  //  1. Set up conditions to trigger a change in reward probabilities
  //  2. Set up behavior upon a left poke
  //  3. Set up behavior upon a right poke
  //////////////////////////////////////////////////////////////////////////////////
  fed3.run();                                           //Call fed.run at least once per loop

  // This is part 1. In this example, reward probabilities will be switched when 30 rewards
  // (value of fed3.pelletsToswitch assigned in line 35) are obtained. Notice that in this example
  // the reward probability of left + reward probability of right always add to 100. Additionally
  // in this example, the reward probabilities in the new block are not allowed to be the same to
  // the reward probability of the previous block.
  if (pellet_counter == fed3.pelletsToSwitch) {
    pellet_counter = 0;
    new_prob = probs[random(0,2)];
    if (! fed3.allowBlockRepeat) {
      while (new_prob == fed3.prob_left) {
        new_prob = probs[random(0,2)];
      }
      fed3.prob_left = new_prob;
      fed3.prob_right = 100 - fed3.prob_left;
    }
    else {
      fed3.prob_left = new_prob;
      fed3.prob_right = 100 - fed3.prob_left;
    }
  }
  
  // This is part 2. This is the behavior of the task after a left poke.
  // Notice that in this example pellet_counter only increases if a pellet
  // was actually delivered (fed.Feed() is called). Additionally, the timeout
  // resets if the mouse pokes during timeout, and also white noise is present
  // through the whole timeout
  if (fed3.Left) {
    fed3.BlockPelletCount = pellet_counter;
    fed3.logLeftPoke();                                   //Log left poke
    delay(1000);
    if (random(100) < fed3.prob_left) {                        //Select a random number between 0-100 and ask if it is between 0-80 (80% of the time).  If so:
      fed3.ConditionedStimulus();                         //Deliver conditioned stimulus (tone and lights)
      fed3.Feed();                                        //Deliver pellet
      pellet_counter ++;                                  //Increase pellet counter by one
    }
    else {                                                //If random number is between 81-100 (20% of the time)
      fed3.Tone(300, 600);                               //Play the error tone
      fed3.Timeout(timeoutIncorrect, true, true);
    } 
    last_poke = "Left";
  }

  // This is part 3. This is the behavior of the task after a right poke.
  // Notice that in this example the behavior after a right poke is exactly the
  // same as the the behvaior after a left poke.
  if (fed3.Right) {
    fed3.BlockPelletCount = pellet_counter;
    fed3.logRightPoke();                                  //Log Right poke
    delay(1000);
    if (random(100) < fed3.prob_right) {                       //Select a random number between 0-100 and ask if it is between 80-100 (20% of the time).  If so:
      fed3.ConditionedStimulus();                         //Deliver conditioned stimulus (tone and lights)
      fed3.Feed();                                        //Deliver pellet
      pellet_counter ++;                                  //Increase pellet counter by one
    }
    else {                                                //If random number is between 0-80 (80% of the time)
      fed3.Tone(300, 600);                               //Play the error tone
      fed3.Timeout(timeoutIncorrect, true, true);
    }
    last_poke = "Right";
  }
}

```
## References

Robbins, H. (1952). Some aspects of the sequential design of experiments. _Bulletin of the American Mathematical Society_, 58(5), 527–535.

Sutton, R. S., & Barto, A. G. (1998). _Reinforcement Learning: An Introduction. MIT Press._

Daw, N. D., O’Doherty, J. P., Dayan, P., Seymour, B., & Dolan, R. J. (2006). Cortical substrates for exploratory decisions in humans. _Nature_, 441(7095), 876–879.