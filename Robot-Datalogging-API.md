# Introduction

For 2016, a system is implemented to log data on the robot for each match. This is for a variety of purposes:

  * Diagnosing transient failures
  * Drivetrain performance evaluation
  * Battery Performance evaluation
  * Algorithm Evaluation

The data is captured at every control loop (each time any *Periodic() method is called). It is recorded into a uniquely-named .csv file per call to the init() method.

# File format

A CSV file is a sorta-standard format of saving rows & columns of data (kinda like an excel sheet). Data will be saved in a human-readable (non-binary) format. This means you can manually open up a file and see the numerical values.

Each CSV file will be named using the following format - "log_#.txt" where # is the smallest integer to produce a unique filename. The files will all be in the same spot on a USB drive attached to the roboRIO. The folder will be named "logs_2016", and will be at the root of the USB drive. Per the roboRIO manual at [NI's webpage](https://decibel.ni.com/content/docs/DOC-30419), the USB drive will always be mounted to /U/ on the linux filesystem. This means that, on the RoboRIO, the full path _should_ be "/U/"