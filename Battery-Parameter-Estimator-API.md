# Introduction

The Battery Parameter Estimator used in 2016 is an algorithm which attempts to determine various parameters about the battery (open circuit voltage and equivalent series resistance). It does this by looking at windows of current draw & battery voltage samples taken from the PDP, and estimating a new set of battery parameters with variable confidence, based on the spread of sample points. The confidence is needed since for steady state operation, all of the I/V sample pairs in the voltage will be at approximately the same location (leading to lots of error in extrapolating them). For more transient conditions, the pairs are more spread out and provide better estimation.

Algorithm used is based on part of [this whitepaper](https://drive.google.com/file/d/0B2F89Kf8yBh9SFVYOEVuR1dXa00/view?usp=sharing)

# Constructor 

    BatteryParamEstimator bat_est = new BatteryParamEstimator(int length)

The constructor takes one argument - the length of the window to use for estimating the battery parameters. Longer windows generally lead to more accurate estimation, but induce more delay into the response of the algorithm's output to actual changes in the battery. Length should be in samples.

For starting, simulation showed an effective length was 2 seconds long (which is equal to 2/0.02 = 100 samples).

# Methods

## Setting Confidence Threshold

    bat_est.setConfidenceThresh(double Thres_A);

The confidence threshold is the minimum spread (standard deviation) of current readings in a given window of samples such that the window's estimate for ESR and Voc are trustable. Simulation has shown a threshold of 7.0 Amps is a good starting point.

## Updating the Estimate

    bat_est.updateEstimate(double measSysVoltage_V, double measSysCurrent_A);

The Update Estimate method takes the most recent system voltage and current measured from the PDP (in Volts and Amps respectively) and attempts to make new estimates for ESR and Voc. The actual estimates are only updated if the confidence is high enough. However, all that complexity is hidden.

Just be sure to call updateEstimate every control loop.

## Getting present estimates

    double present_esr  = bat_est.getEstESR();
    double present_voc  = bat_est.getEstVoc();
    boolean present_conf = bat_est.getEstConfidence();

After updateEstimate() has been run, these three getter functions may be called to retrieve the most recent estimates for equivalent series resistance (ESR) and open-circuit voltage (Voc). Additionally, you can query whether the most recent window had sufficient spread to have confidence in the estimate.

## Solving for voltage drop

Given an estimated current draw from the robot, the battery parameter estimator will also provide an estimate of system voltage, given the present battery condition.

    double estimated_Vsys = bat_est.getEstVsys(double Idraw_A);

Idraw_A is the estimated current to be drawn from the battery. The number returned is the predicted system voltage.

This method is designed to be used in conjunction with the CIMCurrentEstimator. Given some driver commands, the current drawn from the CIM motors will be estimated. This, along with expected compressor or background currents, can be added up to form the "Idraw_A" argument. Then, calling the getEstVsys with that estimted current draw will return the estimated system voltage. If the system voltage looks like it will drop too low, the software can perform some mitigation strategy (such as reducing the motor commands)

## Max allowable current draw

Given a minimum allowable system voltage, the battery parameter estimator will also provide an estimate of the maximum current which may be drawn out of the battery, given the present battery condition.

    double max_current_draw = bat_est.getMaxIdraw(double VsysMin_V);

VsysMin_V is the minimum allowable system voltage. 8.0 volts is a good number to start with here. It may be adjusted up or down as needed. 

Remember that "max_current_draw" is just an estimate. However, if VsysMin_V has enough of a margin of error, and max_current_draw can be obeyed with relative ease, this should very much help eliminate the danger of brownouts on the robot.
    