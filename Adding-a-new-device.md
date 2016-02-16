## Overview
In timelapse-sony application, each Sony camera has an associated API address.  
You can find current associations in [xml/devices.xml](https://github.com/ThibaudM/timelapse-sony/blob/master/app/src/main/res/xml/devices.xml) file.  
If your device is not listed in this file, don't worry, maybe we can add it.

## Step 1
Firstly, try with one of the 3 following devices: A5100, RX-10, RX-100 mk2, maybe one works with your camera. In this case, let me know by email your camera name and which device you selected.

## Step 2
If Step 1, didn't work, 
* Download and install the following application from your Android device: [RetrieveSonyCameraIP.apk](http://thibaud-michel.com/timelapse/RetrieveSonyCameraIP.apk), if you have a doubt you can recompile it from [sources](http://thibaud-michel.com/timelapse/RetrieveSonyCameraIP-src.zip). You will need to allow applications from unknown sources.
* Connect your camera by Wifi to your Android device.
* Open the app.
* Click on "Start device discovery" and wait.
* If a camera is found, click on it and send the automatic email. If not, send an email with your camera name.