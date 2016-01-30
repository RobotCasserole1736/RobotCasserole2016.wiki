# Introduction

The Robot for 2016 has a pneumatic system for controlling various actuators. An on-board compressor is used to provide pressure to the system. The compressor provides 120PSI of pressure (max) which is stored in multiple tanks. A pressure switch is attached to this system and automatically turns the compressor on and off to maintain max pressure (without exceeding it).

On driver commands, solenoid (valves) can be actuated to direct air into different ends of various cylinders. This causes a shift in motion or force on various parts of the robot.

# Compressor

Use the [compressor](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/Compressor.html) class from WPIlib to configure the compressor. It should be in closed-loop mode, but the driver should be able to disable if needed.

# Solenoid

There are some solenoids on the robot. All are double-solenoids (one circuit to push the valve one way, another to push it the opposite direction). Therefore, the [doubleSolenoid](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/DoubleSolenoid.html) class is used.

The following variables map each double solenoid to the physical ports numbers they are connected to on the Pneumatic Control Module (PCM). Confirm these connections with electrical team.

    static final int SHIFTER_SOL_PCM_PORT_FWD = 1;
    static final int SHIFTER_SOL_PCM_PORT_REV = 2;
    static final int INTAKE_SOL_PCM_PORT_FWD = 3;
    static final int INTAKE_SOL_PCM_PORT_REV = 4;

# Controls

The driver will command lots of different things, and some things will be determined internally. Assume the following boolean variables exist

    boolean upshift_commanded;
    boolean dnshift_commanded;
    boolean intake_up_commanded;
    boolean intake_dn_commanded; 

Each of these booleans should be analyzed every control loop, and the solenoid positions should be adjusted accordingly.

The value of these booleans will have to be populated from driver inputs from joysticks, or other internal conditions detected (such as auto-downshift signals).
