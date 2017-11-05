The most basic troubleshooting step is to unplug and re-attach the iClicker base station USB cord to the computer. This allows the driver to be re-initialized and the iClicker base station to be reset to a consistent state. If the iClicker base station is being powered externally, re-attach that plug as well. If this doesn't help, restart the Django/Channels server. 

On Windows, the USB driver may need to be reinstalled after a system reboot. To fix this, re-launch Zadig (as mentioned in the setup guide) and follow the instructions again to set up the custom iClicker driver.

If the application is not terminated cleanly, and the program is unable to send the "stop polling" message to the iClicker base station, an error about an invalid assertion may appear. The fix is to re-attach the USB cable to the computer, which causes the base station to restart.

If an error such as this appears, ensure that all other instances of the application have exited cleanly:
`libusb0-dll:err [claim_interface] could not claim interface 0, win error: The requested resource is in use`

