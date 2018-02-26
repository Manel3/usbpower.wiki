Welcome to the usbpower wiki!

Here I am going to document my research to develop this first driver.


Similar Microsoft drivers examples: 
* [kbfiltr](https://github.com/Microsoft/Windows-driver-samples/tree/master/input/kbfiltr), approach:
  - It is a upper device filter driver (not lower)
  - It does not prepare or send an URB (USB packet)
  - It creates a raw PDO to allow user space to access the driver
* [toastDrv](https://github.com/Microsoft/Windows-driver-samples/tree/master/general/toaster/toastDrv)
  - I think it creates a generic way to access several drivers from a common place, not sure if it will be usefull for me

## Structures:
[_WDF_USB_CONTROL_SETUP_PACKET](https://github.com/Manel3/usbpower/wiki/_WDF_USB_CONTROL_SETUP_PACKET)

.