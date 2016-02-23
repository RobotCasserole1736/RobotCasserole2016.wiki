# Camera Selection
On our 2016 robot, we are using two of these wide angle USB cameras:

http://www.amazon.com/gp/product/B00VTHD17W

# Streaming the Video
We are streaming them directly from the roboRIO using mjpg-streamer.  For more information on that, check out [this repository](https://github.com/robotpy/roborio-packages/blob/2016/ipkg/mjpg-streamer/README.md).  After installing, enable the second webcam in /etc/init.d/mjpg-streamer on the RIO by uncommenting one line near the middle of the file.

# USB and UVC Video Issues
They don't appear to implement the USB video spec as expected, causing them to each request the full USB bandwidth despite only needing a little bit.  To get around this, we must first add the -y flag to each uvc_video call in the /etc/init.d/mjpg-streamer file to send the raw video stream.  After that, we must enable a uvc video quirk to limit bandwidth (only available with the uncompressed stream).  To do this, create a new file (or edit if existing) on the rio /etc/modprobe.d/uvcvideo.conf and add the following single line

`options uvcvideo quirks=128`

# MJPG Streamer/Switcher SmartDashboard Extension
Finally, after a restart of the RIO we can display the video on SmartDashboard using [this extension](https://github.com/RobotCasserole1736/MJPGStream_SDExtension).