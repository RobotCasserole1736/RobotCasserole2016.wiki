# Introduction

A Median Filter helps to remove noise from a signal. Due to a variety of factors, sensors usually return some value which is the sum both of the actual measurement, plus some randomness. This filter helps to remove most of that randomness.

It removes it by taking the median value of the last couple samples of the signal. The theory here is the randomness is usually zero, but occasionally adds a large offset to the actual measurement. This is called "shot noise". A median filter helps pass through the actual measurement while rejecting occasional bad values.

# Constructor

    MedianFilter med_flt = new MedianFilter(int length, double init_val);

The median filter must be constructed with two arguments. "length" defines how many samples will be considered. 10 or 15 is usually a good start. Bigger lengths will take out more noise, but induce more delay in the signal and have an exponential hit in processing time. "init_val" determines what the samples before the robot started sampling were. Obviously we don't actually know these, but we have to populate the initial filter with something. Usually this can just be zero (and the filter is innacurate until _length_ samples have been collected). For better accuracy set it to the first input to the filter, or to some guessed value as to what the first input should be.

# Methods

    double output = med_filt.filter(double input);

This is where the filter is actually applied to the signal. The input is the present value of the signal, and the output is the present value of the filtered version of the signal.

# Operation

The median filter takes a time-varying input and outputs the median value of that over the past few samples. How many samples are considered is controlled by the length of the filter. By taking the median, the filter rejects large, random perturbations to the signal value (shot noise). See this graph for another explanation:

![Median Filter Operation](http://i.imgur.com/fooSubG.gif)

This is a simulation where a sensor's measured value drops out frequently and briefly (usually a bad electrical connection). Even in the case of a partial electrical failure, the median-filtered signal is a reasonable representation of the actual sensor value.

Since this median operation only looks backward in time, the longer filter lengths induce delay into the signal. Additionally, since taking the median involves a sort operation, there is a non-linear relationship between processing time and filter length (ie, doubling the length will more than double the time to process).
