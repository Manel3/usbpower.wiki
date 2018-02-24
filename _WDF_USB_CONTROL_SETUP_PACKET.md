[_WDF_USB_CONTROL_SETUP_PACKET](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/wdfusb/ns-wdfusb-_wdf_usb_control_setup_packet)
- structure describing setup packet for a USB control transfer.
- it is the **USB device requests** setup packet as described in point 9.3 in USB 2.0 and USB 3.2 specification
- its equivalent in **libusb** is struct **libusb_control_setup**
- usage as:
  * Packet.bm.Request.Dir
  * Packet.bm.Request.Type
  * Packet.bm.Request.Recipient
  * Packet.bm.Byte
  * Packet.wValue.Value
  * Packet.wValue.Bytes.HiByte
  * Packet.wValue.Bytes.LowByte
  * Packet.wIndex.Value
  * ...
  * Packet.bRequest
  * Packet.wLength