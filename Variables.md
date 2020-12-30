### Variables.  These can be set or recalled in your sketch

- **LeftCount**: Int, total number of pokes on the left nosepoke, initializes to 0 
- **leftInterval**: Int, duration of the last left nosepoke in ms
- **RightCount**: Int, number of pokes on the right nosepoke, initializes to 0 
- **rightInterval**: Int, duration of the last riht nosepoke in ms
- **PelletCount**: Int, total number of pellets dispensed, initializes to 0
- **retInterval**: Int, how long the pellet remained in the well before it was taken in ms. Times out at 60000ms
- **Event**: String, variable containing which type of event triggered the datalogging, options are Left, Right, or Pellet
- **EnableSleep**: Boolean, defaults to "true". Set to "false" to disable sleep functionality. This will drain the battery ~5x faster but can be useful when troubleshooting new programs.
