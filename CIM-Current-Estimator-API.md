# Introduction

For the 2016 drivetrain control strategies, it is useful to be able to estimate the current which will be drawn if a certain motor command is given to the motor set on a gearbox. From physics, we can calculate the current draw through a motor given its speed and applied voltage, along with some physical parameters of the robot. This api wraps up this calculation into a nifty estimator method.


Algorithm used is based on part of [this whitepaper](https://drive.google.com/file/d/0B2F89Kf8yBh9SFVYOEVuR1dXa00/view?usp=sharing)

![Imgur](http://i.imgur.com/WE0ZLny.png)

# Methods

## Constructor

    CIMCurrentEstimator cur_est = new CIMCurrentEstimator(int numMotors, double motorEncRatio, double controllerVDrop_V);

The CIM current estimator is specific to the full-sized CIM motors used on the drivetrain. The motors should be considered in a set. The set of motors is the set mechanically connected together on a gearbox on one side of the drivetrain. For example, this year, we have a four-CIM setup (two for the left, two for the right). Therefore, "numMotors" should be 2, and two CIMCurrentEstimators should be declared (one for the left, one for the right). It is assumed that the voltage applied to each motor in the set is the same.

The motorEncRatio is the conversion factor to convert number of encoder revolutions to number of motor revolutions. If the encoder is mounted directly to the motor output shaft, this number is 1. Otherwise, it's something else. Normally, it can be assumed to be the ratio in the number of teeth on the gears which mesh to join encoder motion to motor motion. Numbers bigger than 1 indicate the motor rotates faster than the encoder does.

The controllerVDrop_V is the voltage drop induced by the motor controller in Volts. This is used to account for the fact that when the "Full forward" command is given to the controller, we don't actually get 100% of the system voltage routed to the motors (some of the energy is dissipated as heat). For starters, it's probably a good idea to just leave this at 0, and then bump it up slightly if needed during tuning.


## Estimator Method

    double estimated_current = cur_est.getCurrentEstimate(double encoderSpeed_radpersec, double sytemVoltage_V, double motorCommand);

The estimator method should be called any time an estimate of drawn current is needed. It returns the estimated current in Amperes.

encoderSpeed_radpersec is the rotational velocity of the encoder, as measured in radians per second. systemVoltage_V is the voltage measured off the battery at the PDP, in Volts. The motorCommand is the [-1,1] ranged number which gets sent to the motor controller. 1 means full forward, -1 means full reverse, 0 means full stop.

# Testing

Validating the parameters of the CIM current estimator requires logging the actual current draw (measured on the PDP) of one bank of motors, and comparing the estimator and measurement results in "steady state" (ie, robot trolling along the ground at a constant speed). If these numbers match, it can be assumed that the estimator will perform better in transient conditions than the actual measurement (since the encoders have a higher bandwidth). 

The method is most importantly used to evaluate if a given set of driver commands will cause the motor current to be excessive, given the present state of the robot (ie, how fast it's going). If the estimated current is too high, some limiting strategy must be employed.