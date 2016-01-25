# Introduction

An Averaging Filter helps to remove noise from a signal. Due to a variety of factors, sensors usually return some value which is the sum both of the actual measurement, plus some randomness. This filter helps to remove most of that randomness.

It removes it by taking the average of the last couple samples of the signal. The theory here is the randomness averages out to zero, and the signal averages out to something non-zero (especially over a relatively short period of time - say, 1 second). Since the sum of two averages is the same as the average of the sums, we conclude that the averaging filter removes mean-zero noise (or more officially, "Gaussian distributed noise" or "White noise").

# Constructor

    AveragingFilter avg_flt = new AveragingFilter(int length, double init_val);

The averaging filter must be constructed with two arguments. "length" defines how many samples will be averaged. 20 or 30 is usually a good start. Bigger lengths will take out more noise, but induce more delay in the signal. "init_val" determines what the samples before the robot started sampling were. Obviously we don't actually know these, but we have to populate the initial filter with something. Usually this can just be zero (and the filter is innacurate until _length_ samples have been collected). For better accuracy set it to the first input to the filter, or to some guessed value as to what the first input should be.

# Methods

    double output = avg_filt.filter(double input);

This is where the filter is actually applied to the signal. The input is the present value of the signal, and the output is the present value of the filtered version of the signal.

# Operation

Fundamentally, an averaging filter will reduce the amount of noise in a signal, at the cost of inducing delay. This image shows this effect quite well:

![Avg Filter Operation](http://matlab.izmiran.ru/help/toolbox/signal/filtfila.gif)

Notice the solid line is a very noisy sine wave, while the output (the dotted line) is much smoother. However, the dotted line's peaks and valleys occur some delay after the peak/valley of the input signal. This is the fundamental engineering tradeoff of averaging filters - the more smoothing which is applied, the more delayed the propagation from input to output becomes.