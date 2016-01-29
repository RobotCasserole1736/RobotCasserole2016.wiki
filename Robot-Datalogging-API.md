# Introduction

For 2016, a system is implemented to log data on the robot for each match. This is for a variety of purposes:

  * Diagnosing transient failures
  * Drivetrain performance evaluation
  * Battery Performance evaluation
  * Algorithm Evaluation

The data should be captured at every control loop (each time any *Periodic() method is called). It is recorded into a uniquely-named .csv file per call to the .init() method.

# File format

A CSV file is a sorta-standard format of saving rows & columns of data (kinda like an excel sheet). Data will be saved in a human-readable (non-binary) format. This means you can manually open up a file and see the numerical values.

Each CSV file will be named using the following format - "log_#.txt" where # is a string of numbers representing the time and date of log creation. The files will all be in the same spot on a USB drive attached to the roboRIO. The folder will be named "data_captures_2016", and will be at the root of the USB drive. Per the roboRIO manual at [NI's webpage](https://decibel.ni.com/content/docs/DOC-30419), the USB drive will always be mounted to /U/ on the linux filesystem. This means that, on the RoboRIO, the full path _should_ be "/U/data_captures_2016/"

The first row of the csv file will be the names of the channels, and the second row will be the units for each row. 

Per tool requirements, the very first column of the log file must have a name of "TIME" and units of "sec". The FPGA timestamp should be recorded into this column for accurate tracking of when the data was read from memory onto disk.

# Constructor

The CSV logger has no specific constructor method. A new logger may still be declared as follows:

    CsvLogger logger = new CsvLogger();

# Methods

## Initialization

Before anything can be written to the log, a new log must be initialized. This is done with the init method. This should be called in autonomousInit(), teleopInit(), and testInit() for the robot. It takes two arguments - both should be arrays of strings. The first is the list of log signal names (first row in the CSV), and the second is the units for each signal logged. Each signal must have both a name and a unit, so make something up if you can't think of anything. The method will return a 0 on successful initialization, and non-zero on failure to initialize the new log file. Additionally, messages are logged to the console. If a log is already opened, this method prints a warning but does nothing else.

    ret_val = logger.init(logger_fields, units_fields);

## Logging

During autonomousPerioidic(), teleopPeriodic(), and testPerioidic(), the writeData() method should be called. Write Data takes a variable number of arguments - all should be of type double. Each argument is written as text to a column in the output CSV. As with other methods, 0 is returned on a successful write, and non-zero on issues. Additionally, messages are logged to the console. If no log is opened, this method prints a warning and does nothing.

    ret_val = logger.writeData(double.. inputs);

## Flush file to disk

To improve efficiency, actually writing to the file on disk is buffered and delayed until enough data is ready, then a large block is written at once. However, sometimes it is desired to force whatever is available to be written to disk without waiting for a full block. For example, in a brownout condition, the roboRIO is in danger of shutting down. Therefore, we want to get whatever we have to disk. This is accomplished by the forceSync() method. This method returns 0 on a successful flush to disk, and -1 on any failures. If no log is opened, this method prints a warning and does nothing.

    	if(ds.isBrownedOut()) {
    		ret_val = logger.forceSync();
    	}

## Close Log

To ensure log is fully written to disk, the log must be closed when logging is done. The best place to do this is in the disabledInit() function. The close() method takes no arguments, returns 0 on a successful file close, and a non-zero number on any issues while closing the file.

    ret_val = logger.close();

# Sample log fields

The suggestion is to log any and everything of use. Here is one sample:

	//Data Logger
	CsvLogger logger = new CsvLogger();
	static final String[] logger_fields = {"TIME",
			                               "MatchTime", 
			                               "BrownedOut", 
			                               "FMSAttached", 
			                               "SysActive", 
			                               "MeasuredPDPVoltage",
			                               "MeasuredRIOVoltage",
			                               "MeasuredCurrent",
			                               "EstLeftDTCurrent",
			                               "EstRightDTCurrent",
			                               "EstBattESR",
			                               "EstBatVoc",
			                               "EstBatConfidence",
			                               "EstVsys",
			                               "DriverFwdRevCmd",
			                               "DriverLftRtCmd",
			                               "LeftDTVoltage",
			                               "RightDTVoltage",
			                               "LeftDTSpeed",
			                               "RightDTSpeed",
			                               "AccelX",
			                               "AccelY",
			                               "AccelZ"};
	static final String[] units_fields = {"sec",
			                              "sec",
			                              "bit",
			                              "bit",
			                              "bit",
			                              "V",
			                              "V",
			                              "A",
			                              "A",
			                              "A",
			                              "Ohm",
			                              "V",
			                              "bit",
			                              "V",
			                              "cmd",
			                              "cmd",
			                              "V",
			                              "V",
			                              "RPM",
			                              "RPM",
			                              "G",
			                              "G",
			                              "G"};

    	ret_val = logger.writeData( Timer.getFPGATimestamp(),
    								  ds.getMatchTime(), 
			    				     (ds.isBrownedOut()?1.0:0.0),
			    				     (ds.isFMSAttached()?1.0:0.0),
			    				     (ds.isSysActive()?1.0:0.0),
			    				      pdp.getVoltage(),
			    				      ds.getBatteryVoltage(),
			    			          pdp.getTotalCurrent(),
			    			          driveTrain.getLeftMotorCurrent(),
			    			          driveTrain.getRightMotorCurrent(),
			    			          bpe.getEstESR(),
    								  bpe.getEstVoc(),
    								  (bpe.getConfidence()?1.0:0.0),
    								  bpe.getEstVsys(driveTrain.getLeftMotorCurrent() + driveTrain.getRightMotorCurrent() + 5),
			    			          joy1.getRawAxis(XBOX_LSTICK_YAXIS),
			    			          joy1.getRawAxis(XBOX_RSTICK_XAXIS),
			    			          driveTrain.leftMotor_1.get(),
			    			          -driveTrain.rightMotor_1.get(),
			    			          driveTrain.leftEncoder.getRate()*9.5492, //report rate in RPM
			    			          driveTrain.rightEncoder.getRate()*9.5492,
			    			          accel_RIO.getX(),
			    					  accel_RIO.getY(),
			    					  accel_RIO.getZ()
			    					 );

