# Introduction

The Robot for 2016 has a pneumatic system for controlling various actuators. An on-board compressor is used to provide pressure to the system. The compressor provides 120PSI of pressure (max) which is stored in multiple tanks. A pressure switch is attached to this system and automatically turns the compressor on and off to maintain max pressure (without exceeding it).

On driver commands, solenoid (valves) can be actuated to direct air into different ends of various cylinders. This causes a shift in motion or force on various parts of the robot.

# Compressor

Use the [compressor](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/Compressor.html) class from WPIlib to configure the compressor. It should be in closed-loop mode, but the driver should be able to disable if needed.

# Solenoid

There are some solenoids on the robot. All are double-solenoids (one circuit to push the valve one way, another to push it the opposite direction). Therefore, the [doubleSolenoid](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/DoubleSolenoid.html) class is used.

The following variables map each double solenoid to the physical ports numbers they are connected to on the Pneumatic Control Module (PCM). Confirm these connections with electrical team.

    static final int SHIFTER_SOL_PCM_PORT_A = 1;
    static final int SHIFTER_SOL_PCM_PORT_B = 1;
