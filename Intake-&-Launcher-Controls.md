# Introduction 

The Launcher and Intake mechanism work together to gather boulders and launch them through the high goal or low goal. Due to the mechanical design, there are special sequences needed for properly controlling them.

# Inputs

As input, it is assumed that two sensors are available:
  * Encoder for Launch Wheel
    * This is used to control a PID loop and ensure the launch wheel is at the proper speed (error ~= 0) before launching the ball
    * If this encoder ever breaks or disconnects ("is faulted"), the launch wheel will be simply set to max speed and assumed to be going fast enough.
  * Sensor to detect ball in Carry position
    * An IR sensor or force sensor will return a boolean True when the ball is in the carry position, false otherwise.

As a backup, the current pulled by the intake motor may also be used to detect the ball-in-carry-position condition

# Outputs

The output of the algorithm primarily controls two motors:

  * Setpoint for the Launch Motor
  * Voltage command for the intake motor.

Additionally, the Driver Station and/or LED's will be adjusted per the current state of the system.

# Driver operation

This section will describe how the maipulator operator (driver 2) will provide inputs to the algorithm.

At the start of teleop, the robot will approach a boulder with the intent to pick it up. As the robot approaches, the manipulator operator should press and hold the **Intake Button**. The boulder will be drawn into the robot and pulled into the carry position.

Once in the carry position, the intake will automatically shut off. At this point, the **Intake Button** may be released. The robot should then be driven toward and up to one of the goals.

If scoring in the low goal is desired, the manipulator operator should press and hold the **Eject Button** until the builder is delivered into the low goal

If scoring in the high goal is desired, the manipulator operator should press and release the **Prep to Shoot Button** as the robot drives up to the goal (but not while on the defenses). This will prep the launch system. Once the robot is in position (as verified by the camera), the manipulator operator should press and hold the **Launch Button** until the builder has been fully ejected from the launcher.

If a more rapid launch is needed, the manipulator operator may instead press and hold the **Launch Button**. This will force the launch mechanism through the full launch sequence as fast as possible.

If the shooter has been prepped to take a shot, but the driver wishes to cancel, the **Intake Button** should be held. This will spool down the launch wheel and lock the ball back in the carry position.

If at any time it is desired to get rid of a boulder in the intake system, press and hold the **Eject Button** until the boulder is ejected from the intake.

In the event of a failure of the "Ball in Carry Position" sensor, the manipulator operator may press and hold the **Intake Override Button**. This will run the intake to pull in boulders, but will not automatically stop once the builder is in the carry position. Additionally, when the button is releases, it will be assumed that the boulder is seated properly in the carry position. The operator must take care to ensure the ball is in fact seated properly, and not run the intake too long - this might damage the boulder and induce a penalty.

In the event of a launch motor encoder failure, the system will still progress through states as normal. However, there may be a slight increase in the launch prep time, and accuracy may be decreased.

# State diagram

![State Diagram](http://i.imgur.com/IIeVALW.png)

# Algorithm Description

## State Meanings

### Stopped, No Ball

This is the state entered when the robot is first turned on. In this state, the meaning is the robot has no ball in its intake and is not running any motors.

### Intake

When commanded, the intake will begin running and attempt to capture a ball. As long as the driver holds the intake button down, the intake will continue to run. If a ball is acquired and is detected in the carry position, the intake will be stopped regardless of driver commands.

### Eject

The driver always has the ability to command the intake motors to eject whatever they have captured. From any state, if the eject button is pressed, the intake motors should run in reverse as long as that button his held. After release, a ball should not be assumed to be in the carry position.

### Carry Ball

In this state, the sensor has confirmed that a ball is safely lodged in the carry position. In this case, the intake motors should not attempt to further intake the ball, as this would just tear up the field element (a penalty! zoinks!). Until the ball either is dislodged (perhaps by a violent external force?) or the launch sequence is commanded, no motors should run. 

This is the state that the robot should be in while transporting a ball around the field.

### Retract

This is the first step in the launch sequence. The carry position holds the ball against the launch wheel to lock it securely. However, this prevents the launch wheel from spooling up without prematurely ejecting the ball. To counter this, a brief state is needed to retract the ball slightly so it is not in contact with the launch wheel. 

It is guessed that simply reversing the intake motor at a slow velocity for a fixed period of time will be sufficent to consistently retract the ball away from the launch wheel. Alternatively, an encoder may be queried to ensure the retraction phase rotates the intake by a specific number of degrees.

### Wait for SpoolUp

Once the ball has been retracted, it is time to start getting the launch wheel up to speed. In this state, the launch wheel setpoint is commanded to the proper launch velocity. The error is monitored - once the launch wheel is sufficiently close to its setpoint, we can move to the next state.

As a safety backup, the launch may be cancelled by pressing the intake button again. This will jump straight to the wait-for-spooldown state. If the intake button continues to be held, the state machine will tick through to the intake state to lock the boulder back into the carry position.

### Wait for Launch

In this state, the launch wheel is rotating sufficiently fast to power the boulder into the goal. If the wheel ever deviates from the speed setpoint, we will regress into the previous state and wait for the proper speed to be achieved. Once the driver commands a launch, we progress to the next state.

As a safety backup, the launch may be cancelled by pressing the intake button again. This will jump straight to the wait-for-spooldown state. If the intake button continues to be held, the state machine will tick through to the intake state to lock the boulder back into the carry position.

### Launch

At this point, the launch wheel is going sufficiently fast and the driver desires to launch the ball. Therefore, while the launch wheel continues to spin at launch speed, the intake is engaged at a specific speed to deliver the ball into the launch wheel.

The delivery should last for a minimum period of time. After that time has expired, the delivery may continue as long as the driver has the launch button depressed.

### Wait for SpoolDown

Once the ball has been launched, it will take some time for the launch wheel speed to decrease back to stop. It is required to wait for the stop condition before picking up another boulder (this is to prevent premature ejection). Before allowing the intake to be run again, wait until the launch wheel speed has dropped below a given threshold (maybe ~100RPM or so). After the launch wheel speed is slow enough, return to the initial state. After this, the whole intake/launch sequence may start over.

### Intake Override

In the event of an intake sensor failure, we will not be able to determine if a ball is in the carry position or not. Additionally, since the sensor just produces a boolean, it is guaranteed to fail in range (ie, get stuck at 1 or 0). In either case, the failure is undetectable in software, and will limit operation severely. 

To overcome this, a special intake button is provided which bypasses the sensor restriction. This button should be used with caution, as not stopping the intake with a ball in the carry position can easily damage the ball.

When the intake override button is pressed and held, regardless of current state, the intake motors are run at a given speed to intake a ball. Once the button is released, it is assumed that a ball has been put in the carry position (since the sensor data cannot be trusted).

### Carry Ball Override

Once the intake override button is released, we transition to this state. Again, the sensor data cannot be trusted, so it is simply assumed that a ball is in the carry position and never dislodges. If, while in this state, the driver requests the start of a launch sequence, that request is simply honored under the assumption a ball is in the intake. Additionally, we will never transition back to the init state from this state since we have no knowledge of whether the ball has been dislodged or not.

## Overall

For the "Any State" blocks, Eject should take priority over Intake Override. At any time, if no exit condition for a state is met, the robot should remain in the current state.

## Launch wheel encoder fault detection

An additional failure mode considered is the loss of the launch wheel encoder. Due to excessive vibration, physical contact, acts of God, etc., the encoder may not produce the proper speed signal waveform. In this case, it is assumed that the speed reading will go to zero (technically in range)(also, non-zero speed reading failures are not considered).

In this case, the PID algorithm will always report a large error, and the I term will cause the motor to go to full speed.

Detecting this condition requires a few constraints:

  * The current draw of the motor (as measured by the PDP) must be between some min/max thresholds 
    * These thresholds should be based on the motor's current draw while powering the launch wheels with 12V applied. 
    * The max/min ensure that the motor itself has not failed, and the zero encoder reading is correct.
  * The launch wheel speed error must be outside the acceptable range for a given length of time
    * This time should correspond to the amount of time it takes the launch wheel to go from stopped to full speed with 12V applied, plus some margin of error. 
    * The reasoning here is that the motor should be given some time to get to its desired speed. If it can't get there in a normal amount of time, something weird is probably happening.

Since the motor cannot be controlled closed-loop at this point, it is assumed that the full-speed motor will be good-enough for launching the ball. In either case, the motor-failed condition will be reported to the the Driver Station so the drive team may make the correct decision (go for high vs. low goal).

To use this error condition, wait for the designated length of time, then sample the motor current value. If the value is within the specified min/max range, assume the encoder is faulted. Allow the transition from Wait for SpoolUp to Wait for Launch regardless of error. 

## Things to Log to CSV

Be sure to properly utilize the CSV for debugging this algorithm! Things to log from this algorithm:

  * Present state
  * Launch motor current draw
  * Intake motor current draw
  * Driver Intake/Eject/Launch/Override commands.
  * Launch wheel commanded setpoint
  * Launch wheel actual speed (RPM)
  * Ball in Carry Pos. Sensor state
  * Intake motor command
  * Launch wheel encoder good/bad status

## Implementation details

This algorithm should be implemented as its own state machine in its own class. The class should be instantiated once per power-cycle of the roboRIO and maintain state between autonomous, teleop, and disabled (ex: if there is a ball in the carry position at the end of autonomous, the first state in teleop should be "Carry Ball").

It is recommended to create an enumeration for the states possible. Use two variables, present state and next state. On a switch case will activate the proper logic for the present state. Each loop should calculate next state based on present state and driver inputs.

During Autonomous, the inputs should command the state machine the same way the driver would provide inputs from the controller.

## Tunable Constants

The following are the tuned constants with suggested initial values.

    public static final double INTAKE_IN_SPEED = 1.0;

This is the speed to run the intake motor at while in Intake or Intake Override states.
 
    public static final double INTAKE_EJECT_SPEED = -1.0;

This is the speed to run the intake motor at while in Eject state.

    public static final double INTAKE_RETRACT_SPEED = -0.1;

This is the speed to run the intake motor at while in Retract state.

    public static final double INTAKE_RETRACT_TIME_LOOPS = 5;

This is the amount of time (in sec) to reverse the intake motors during the retract phase.

    public static final double LAUNCH_SPEED_RPM = 3000;

This is the RPM speed setpoint for the launch motor in the Wait for Spoolup, Wait for Launch, and Launch states.

    public static final double INTAKE_LAUNCH_FEED_SPEED = 0.8;

This is the speed to run the intake motor when feeding the boulder to the launch wheel during the Launch state.

    public static final double LAUNCH_SPEED_ERR_LMT_RPM = 300;

This is the maximum allowable error for governing transitions between the Wait for SpoolUp and Wait for Launch states.

    public static final double MIN_LAUNCH_TIME_THRESH_LOOPS = 50;

This is the timer threshold for the transition from the Launch to Wait for SpoolDown state 

    public static final double SPOOLDOWN_THRESH_RPM = 100;

This is the threshold speed which must be attained before the transistion from Wait for Spooldown to Stopped, No Ball state occurs.

    public static final double LAUNCH_MOTOR_I_MIN_THRESH_A = 5;
    public static final double LAUNCH_MOTOR_I_MAX_THRESH_A = 20;
    public static final double LAUNCH_MOTOR_ERR_DBNC_TIME_LOOPS = 200;

These variables define the parameters under which the encoder is considered faulted. The min/max current draws should reflect that of the expected motor current draw under nominal load (just the launch wheel rotating). The denounce time should reflect a sufficient amount of time (perhaps avg. time X 2?) for the error to get within the allowable margin. 

Stop speeds may always be assumed to be zero.
