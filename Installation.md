# Hardware
## Required
* KNX home installation
* KNX Ethernet interface
* Router
* Raspberry-Pi

## Optional
* Flukso meter


# Software
An image will be online soon. In the mean time [instructions](https://github.com/BrechtBa/knxcontrol/blob/master/installation/installation.md) to create the image are found in the repository.

 Download it to an 8GB SD card using 'Win32diskImage' or 'dd', plug it into the raspberry pi and connect it to power.

You can access the pi over ssh using 'PuTTy' using ip 192.168.1.2 and port 22. The username is admin, password admin. Make sure your router doesn't dynamically assign something else to this adress.

Run the raspbery pi configuration `sudo raspi-config` and set your timezone

Set the ip of your knx gateway to 192.168.1.3 and static. This must be done in ETS.