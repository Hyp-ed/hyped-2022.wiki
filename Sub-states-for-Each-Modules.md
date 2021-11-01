## Propulsion
### Idle (`kIdle`)
There is nothing much happening here.

### Calibrating (`kCalibrating`)
Firstly, it checks if `state_processor` is initialised and if the motor data is ready. If the data is not ready, it will set it as ready and send the motor data to the central database.

### Acceleration (`kAccelerating`)
Before everything else, it updates the motor data and velocity of the vehicle. Three things are then calculated: the average RPM, maximum current from the batteries, and maximum temperature from the motors. The code then sends the target rpm to the motor controllers, therefore accelerate the vehicle. If everything is not initialised, a message will appear saying "State Processor not initialised".



