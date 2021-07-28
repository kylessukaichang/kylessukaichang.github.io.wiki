* Raspberry Pi 4
  * [VL805 USB controller][1]  
    * The Pi 4 contains two USB 3.0 ports and two USB 2.0 ports which are connected to a VL805 USB controller. 
    * On the Pi 4, the USB controller used on previous models is located on the USB type C port and is disabled by default.  
* [AM4 based systems][4]
  * a total of 254 endpoints per USB 3.0 controller, a massive improvement over current Intel and older AMD architecture. 
    * [Endpoints][2]
    * [USB endpoint][3] 
    * [Endpoint limitations][10]
* [on most Intel XHCI controllers][6]
  * There is a hardware limit of 96 endpoints 
* [Windows – How to increase the maximum number of USB devices that can be connected at one time in Windows 7][7]  
  * One can connect up to 127 devices, including the hub devices, to a single USB host controller. 
* [What is the max number of USB 3.0 ports you can have on a single USB hub?][8]
  * Theoretically speaking, this limit is actually determined by the USB controller in your system.
  * The theoretical maximum for an xHCI USB controller (the type used for USB 3.0) is 255 devices, but most controllers only support 96 or 127.
* [HOW MANY USB DEVICES CAN I CONNECT?][12]  
  * Maximum tiers
    * The tier number for any USB device is the number of non-root hubs in the connection chain plus 2. 
    * The USB specification is limited to a maximum of 7 tiers. 
    * Therefore, for there is a hard limit of 5 daisy-chained hubs (not counting the root hub).
  * Controller v.s hub
    * Keep in mind that many low-cost USB expansion cards just add an internal hub.
  * USB ENDPOINTS
    * Each USB device can define up to 32 endpoints (16 inputs and 16 outputs though one must be a control endpoint)
      * most devices only define 2 or 3 endpoints (e.g. data in, data out, and a control endpoint).
      * Hubs themselves also define at least a control endpoint. 
    * The XHCI specification allows for a massive 7,906 enpoints! 
      * However, common implementations of the XHCI controllers impose their own limit on the total number of endpoints to 96. 
* [Fix: Not Enough USB Controller Resources][9]
* [USBView][5]
* [USB Topology][11]

[1]:<https://www.raspberrypi.org/documentation/hardware/raspberrypi/usb/README.md>
[2]:<https://www.beyondlogic.org/usbnutshell/usb3.shtml#Endpoints>
[3]:<https://docs.microsoft.com/zh-tw/windows-hardware/drivers/usbcon/usb-endpoints-and-their-pipes> 
[4]:<https://helpdeskgeek.com/help-desk/how-to-fix-not-enough-usb-controller-resources-on-windows-10/>
[5]:<https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/usbview?redirectedfrom=MSDN>
[6]:<https://serverfault.com/questions/683404/intel-usb-3-0-extensible-host-controller-exceeded-number-of-supported-devices>
[7]:<https://itectec.com/superuser/how-to-increase-the-maximum-number-of-usb-devices-that-can-be-connected-at-one-time-in-windows-7/>
[8]:<https://www.quora.com/What-is-the-max-number-of-USB-3-0-ports-you-can-have-on-a-single-USB-hub>
[9]:<https://appuals.com/fix-not-enough-usb-controller-resources/>
[10]:<https://www.cambrionix.com/help_pages/connecting-devices/endpoint-limitation>
[11]:<http://www.usblyzer.com/usb-topology.htm>
[12]:<https://acroname.com/blog/how-many-usb-devices-can-i-connect>