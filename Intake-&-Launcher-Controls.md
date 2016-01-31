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

# State diagram

![State Diagram](http://i.imgur.com/FytlsmM.png)

# Algorithm Description

## State Meanings

## Tunable Constants

The following are the tuned constants with suggested initial values.

   public static final double INTAKE_IN_SPEED = 1.0;

This is the speed to run the intake motor at while in Intake or Intake Override states.
 
   public static final double INTAKE_EJECT_SPEED = -1.0;

This is the speed to run the intake motor at while in Eject state.

   public static final double INTAKE_RETRACT_SPEED = -0.1;

This is the speed to run the intake motor at while in Retract state.

   public static final double LAUNCH_SPEED_RPM = 3000;

This is the RPM speed setpoint for the launch motor in the Wait for Spoolup, Wait for Launch, and Launch states.

##