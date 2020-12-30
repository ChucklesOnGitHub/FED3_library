### These can be called in your sketch 
> Poke functions.  
- **logLeftPoke()**: Causes FED3 to increment **LeftCount** and log the left poke and duration to the SD card
- **logRightPoke()**: Causes FED3 to increment **RightCount** and log the right poke and duration to the SD card

> Feeding functions
- **Feed()**: Causes FED3 to drop a pellet. FED3 will continue attempting to drop pellet until it is detected in the pellet well, and will initiate jam clearing operations automatically if it fails to dispense on the following schedule: Every 5th attempt (**MinorJam**); Every 10th attempt (**VibrateJam**); Every 10th attempt (**ClearJam**). Once it detects a pellet it increments **PelletCount** and waits for up to 60 seconds for the pellet to be removed so it can calculate **retInterval**.  
- **MinorJam()**: Causes FED3 pellet disk to make a small backwards movement 
- **VibrateJam()**: Causes FED3 pellet disk to make a vibrating movement for ~10 seconds, stopping this movement if a pellet is detected
- **ClearJam()**: Causes FED3 pellet disk to make a full rotation backwards and forwards, stopping this movement if a pellet is detected
- **Timeout(seconds)**: Starts a timeout period, length controlled by **seconds**.  Duration of timeout counts down on FED3 screen. 
```c
Example: fed3.Timeout(10) will make FED unresponsive for 10 seconds when called.
```

> Audio and Neopixel functions
- **pixelsOff()**: Turn all Neopixels off
- **ConditionedStimulus()**: Turn all pixels on a green/blue color and a 4000Hz tone for 200ms
- **Click()**: Short "click" (800Hz tone for 8ms)
- **Noise()**: ~500ms random noise stimulus

> FED3 output port
- **BNC(delay, number)**: Send **number** of pulses of length **delay** from the BNC output port. 
```c
Example: fed3.BNC(20, 5) will send five 20ms pulses from the port. 
```

> Display functions
- **UpdateDisplay()**: Update all values on FED3 display

> SDcard logging functions
- **logdata()**: Log current data to the SD card. This will print one line to the data file containing the following fields:


``` 
MM:DD:YYYY hh:mm:ss, LibaryVersion_Sketch, Device_Number, Battery_Voltage, Motor_Turns, Trial_Info, FR, Event,
Active_Poke, Left_Poke_Count, Right_Poke_Count, Pellet_Count, Block_Pellet_Count, Retrieval_Time, Poke_Time
```
