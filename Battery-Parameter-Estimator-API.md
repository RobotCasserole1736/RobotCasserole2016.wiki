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

    double present_esr = bat_est.getEstESR();
    double present_voc = bat_est.getEstESR();
    double present_bat_est.getEstESR();
    