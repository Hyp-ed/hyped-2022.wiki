## Propulsion
### Idle (`kIdle`)
`/src/propulsion/main.cpp`

Only used for transitioning.

### Calibrating (`kCalibrating`)
`/src/propulsion/main.cpp`

Firstly, it checks if `state_processor` is initialised and if the motor data is ready. If the data is not ready, it will set it as ready and send the motor data to the central database.

### Ready (`kReady`)
`/src/propulsion/main.cpp`

### Acceleration (`kAccelerating`)
`/src/propulsion/state_processor.cpp`

Before everything else, it updates the motor data and velocity of the vehicle. Three things are then calculated: the average RPM, maximum current from the batteries, and maximum temperature from the motors. The code then sends the target rpm to the motor controllers, therefore accelerate the vehicle. If everything is not initialised, a message will appear saying "State Processor not initialised".

### Failure Braking (`kEmergencyBraking`)
`src/propulsion/controller.cpp`

Quick warning, although it is named `kEmergencyBraking` in the file, it technically uses `kFailureBraking` from the state machine codebase and the switch happens in `main.cpp`. It sends a message to the motor controllers to stop all processes and logs it in the console.

### Cruising (`kCruising`), Nominal Braking (`kNominalBraking`)
`src/propulsion/main.cpp`

In these states, a message is sent to motor controllers to stop all processes and logs it in the console.


## Telemetry
### Ready (`kReady`)
`src/telemetry/main.cpp`

It sends and receive data from the main threads.

### Other states
`src/telemetry/writer.cpp`

Sends a message for each state transition to the client.
## Brakes

## Navigation
### Calibrating (`kCalibrating`)
`src/navigation/main.cpp`

Checks whether the navigation module has been initialized, if so, then it calibrates for gravity.

### Accelerating (`kAccelerating`)
`src/navigation/main.cpp`

Checks if the initial timestamp has been set - if not then a timestamp is initialized for integration and the function to check if the timestamp has been initialized (`setHasInit`) is set to true. 

### Emergency Braking (`kEmergencyBraking`), Cruising (`kCruising`), Nominal Braking (`kNominalBraking`)
`src/navigation/main.cpp`
 
The `navigate` command is used here, which takes acceleration readings from IMU, applies the Kalman filter (*link documentation here*) , integrates and then updates the central data structure with new values.

### Other States (`kIdle` and `kReady`)
`src/navigation/main.cpp`

Only used for transitioning.


## Sensors

