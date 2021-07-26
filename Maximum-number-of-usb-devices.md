* [Hardware limitations on USB endpoints (XHCI)][1]
  * windows 8 is able to support at least 18 connected devices, plus several hubs. 
  * Debian systems, however, have issues at about 12 devices and we see that the XHCI driver is reaching its endpoint limitation. 
  * We guess that this limitation is 64 endpoints (since hubs can consume 4 or 5 endpoints each)


[1]:<https://community.intel.com/t5/Embedded-Intel-Core-Processors/Hardware-limitations-on-USB-endpoints-XHCI/td-p/264556?profile.language=en>