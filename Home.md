Welcome to the CANviaUSB wiki!

### Where to download the FTDI drivers from

<li> Stop CANviaUSB and disconnect all CAN2USB adapter from your PC</li>
<li> Download and install the <a href=http://www.ftdichip.com/Drivers/CDM/CDM20814_Setup.exe>D2XX direct drivers</a> from www.ftdichip.com</li>
<li> Reconnect the adapter and restart CANviaUSB </li>
  
### How to use CANviaUSB Alpha with the Tiny-CAN Adapter from MHS Elektronik.
CANviaUSB might not install all necessary/latest drivers to use the Tiny-CAN Adapter</p>
To install the necessary drivers proceed with the following steps:
<li> Disconnect the Tiny-CAN Adapter from your PC</li>
<li> Download and unpack the latest tiny_can_xxx.zip file from the <a href=" http://www.mhs-elektronik.de/cgi-bin/files.pl?id1=2&id2=9">MHS Elektronik download page</a></li>
<li> Launch the file CDM 2.xx.xx.exe located in the tiny_can_xxx.zip file</li>
<li> Copy the file mhstcan.dll located in the can_api directory from the tiny_can_xxx.zip file to the directory where CANviaUSB is installed (f.e. C:\Programme\CANviaUSB)</li>
<li> Restart the PC and connect the Tiny-CAN Adapter to your PC</li>